# Kubernetes + Docker

একটি NestJS মাইক্রোসার্ভিস প্রজেক্টকে Docker দিয়ে image বানিয়ে Kubernetes-এ চালানোর ধাপে ধাপে নির্দেশিকা।

## সূচিপত্র

1. Docker আর Kubernetes কেন
2. মূল ধারণাগুলো
3. প্রজেক্ট: দুটি সার্ভিস
4. Docker image বানানো
5. Cluster তৈরি
6. Manifest লেখা
7. Deploy ও পরীক্ষা
8. Scaling ও load balancing
9. Update ও rollback
10. Autoscaling (HPA)
11. সমস্যা খুঁজে বের করা
12. বাস্তব production-এ আর যা লাগবে

---

## ১. Docker আর Kubernetes কেন

**Docker** আপনার অ্যাপ, তার dependency আর runtime একসাথে একটি **image**-এ বেঁধে ফেলে। সেই image থেকে চালু হওয়া instance-কে বলে **container**। ফলে অ্যাপ সব মেশিনে একইভাবে চলে।

কিন্তু container অনেকগুলো হলে প্রশ্ন আসে: কোনোটা বন্ধ হয়ে গেলে কে আবার চালু করবে? চাপ বাড়লে সংখ্যা কে বাড়াবে? নতুন version কীভাবে downtime ছাড়া যাবে? এই কাজগুলো করে **Kubernetes** (সংক্ষেপে K8s)।

| বিষয় | শুধু Docker / Compose | Kubernetes |
|---|---|---|
| পরিধি | সাধারণত একটি মেশিন | অনেক মেশিনের cluster |
| বন্ধ হওয়া container | restart policy অনুযায়ী | নতুন Pod তৈরি করে কাঙ্ক্ষিত সংখ্যা ধরে রাখে |
| Scaling | হাতে | হাতে বা স্বয়ংক্রিয় |
| Update | নিজে সামলাতে হয় | Rolling update ও rollback আছে |

Kubernetes-এর মূল চিন্তা: আপনি **কী চান** সেটা YAML-এ লিখবেন (desired state), আর Kubernetes বাস্তব অবস্থাকে সেটার সাথে মিলিয়ে রাখবে।

## ২. মূল ধারণাগুলো

| Object | কাজ |
|---|---|
| Cluster | সব node মিলিয়ে পুরো ব্যবস্থা |
| Node | একটি মেশিন (VM বা physical) |
| Pod | সবচেয়ে ছোট একক; ভেতরে এক বা একাধিক container |
| Deployment | কয়টি Pod থাকবে ও কীভাবে update হবে |
| Service | Pod-গুলোর জন্য স্থায়ী নাম ও ঠিকানা |
| ConfigMap | সাধারণ configuration |
| Secret | password, token ইত্যাদি সংবেদনশীল তথ্য |
| Namespace | resource আলাদা করে রাখার জায়গা |

Pod অস্থায়ী: মুছে গিয়ে নতুন তৈরি হলে IP বদলে যায়। তাই এক সার্ভিস অন্য সার্ভিসকে Pod IP দিয়ে নয়, **Service-এর নাম** দিয়ে ডাকে। Kubernetes-এর ভেতরের DNS সেই নামকে ঠিকানায় রূপান্তর করে। অর্থাৎ সাধারণ ক্ষেত্রে service discovery-র জন্য আলাদা করে Consul লাগে না।

```
ব্রাউজার
   |  port-forward (localhost:8080)
   v
[Service: api-gateway :80]
   v
[Pod: api-gateway] x2
   |  TCP, host = "product-service"
   v
[Service: product-service :3001]
   v
[Pod: product-service] x2
```

## ৩. প্রজেক্ট: দুটি সার্ভিস

`api-gateway` HTTP request নেয় এবং TCP transport দিয়ে `product-service`-কে ডাকে।

```
k8s-demo/
├── src/
│   ├── gateway/main.ts
│   └── product/main.ts
├── k8s/
├── Dockerfile
├── .dockerignore
├── package.json
└── tsconfig.json
```

বোঝার সুবিধার জন্য প্রতিটি সার্ভিস একটি ফাইলে রাখা হয়েছে। সেটআপ:

```bash
mkdir -p k8s-demo/src/gateway k8s-demo/src/product k8s-demo/k8s
cd k8s-demo
npm init -y
npm i @nestjs/common @nestjs/core @nestjs/microservices @nestjs/platform-express reflect-metadata rxjs
npm i -D typescript @types/node
```

`package.json`-এর `scripts` অংশ:

```json
{
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "start:gateway": "node dist/gateway/main.js",
    "start:product": "node dist/product/main.js"
  }
}
```

**`tsconfig.json`**

```json
{
  "compilerOptions": {
    "module": "commonjs",
    "target": "ES2022",
    "outDir": "dist",
    "rootDir": "src",
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "strict": true,
    "skipLibCheck": true,
    "types": ["node"]
  },
  "include": ["src"]
}
```

**`src/product/main.ts`**

```ts
import { Controller, Module } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { MessagePattern, MicroserviceOptions, Transport } from '@nestjs/microservices';
import { hostname } from 'os';

@Controller()
class ProductController {
  @MessagePattern({ cmd: 'get_products' })
  getProducts() {
    return {
      servedBy: hostname(),
      products: [{ id: 1, name: 'Keyboard', price: 1200 }],
    };
  }
}

@Module({ controllers: [ProductController] })
class ProductModule {}

async function bootstrap() {
  const app = await NestFactory.createMicroservice<MicroserviceOptions>(ProductModule, {
    transport: Transport.TCP,
    options: { host: '0.0.0.0', port: Number(process.env.PORT ?? 3001) },
  });
  app.enableShutdownHooks();
  await app.listen();
}
bootstrap();
```

মূল বিষয়:

- `host: '0.0.0.0'`: container-এর বাইরে থেকে আসা connection নেওয়ার জন্য। `localhost` দিলে অন্য Pod পৌঁছাতে পারবে না।
- `servedBy: hostname()`: কোন Pod উত্তর দিল সেটা দেখায় (Pod-এর hostname তার নাম)।
- `enableShutdownHooks()`: Kubernetes Pod বন্ধ করার আগে `SIGTERM` পাঠায়; অ্যাপ তখন গুছিয়ে বন্ধ হতে পারে।

**`src/gateway/main.ts`**

```ts
import { Controller, Get, Inject, Module } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { ClientProxy, ClientsModule, Transport } from '@nestjs/microservices';

@Controller()
class GatewayController {
  constructor(@Inject('PRODUCT_SERVICE') private readonly client: ClientProxy) {}

  @Get('health')
  health() {
    return { status: 'ok' };
  }

  @Get('products')
  products() {
    return this.client.send({ cmd: 'get_products' }, {});
  }
}

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'PRODUCT_SERVICE',
        transport: Transport.TCP,
        options: {
          host: process.env.PRODUCT_HOST ?? 'localhost',
          port: Number(process.env.PRODUCT_PORT ?? 3001),
        },
      },
    ]),
  ],
  controllers: [GatewayController],
})
class GatewayModule {}

async function bootstrap() {
  const app = await NestFactory.create(GatewayModule);
  app.enableShutdownHooks();
  await app.listen(Number(process.env.PORT ?? 3000), '0.0.0.0');
}
bootstrap();
```

`PRODUCT_HOST` environment variable থেকে আসে। নিজের মেশিনে এটি `localhost`, আর Kubernetes-এ `product-service`। কোড বদলাতে হয় না।

Local-এ পরীক্ষা (দুটি আলাদা terminal):

```bash
npm run build
npm run start:product
npm run start:gateway
curl http://localhost:3000/products
```

## ৪. Docker image বানানো

**`Dockerfile`**

```dockerfile
# ---- Stage 1: build ----
FROM node:24-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY tsconfig.json ./
COPY src ./src
RUN npm run build

# ---- Stage 2: runtime ----
FROM node:24-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app/dist ./dist
ARG APP
ENV APP=$APP
USER node
CMD ["sh", "-c", "exec node dist/$APP/main.js"]
```
**`.dockerignore`**

```text
node_modules
dist
.git
*.log
```

| লাইন | অর্থ |
|---|---|
| `FROM node:24-alpine AS builder` | build করার জন্য প্রথম stage |
| `COPY package*.json ./` তারপর `npm ci` | dependency না বদলালে Docker আগের cache ব্যবহার করে |
| দ্বিতীয় `FROM` | পরিষ্কার runtime image; TypeScript বা source code থাকে না |
| `npm ci --omit=dev` | শুধু production dependency |
| `ARG APP` ও `ENV APP` | একই Dockerfile থেকে দুটি আলাদা image |
| `USER node` | root হিসেবে না চালানো |
| `exec node ...` | Node প্রধান process হয়, তাই `SIGTERM` সরাসরি পায় |

```bash
docker build --build-arg APP=gateway -t api-gateway:1.0 .
docker build --build-arg APP=product -t product-service:1.0 .
docker images
```

> **Nx monorepo ব্যবহার করলে:** builder stage-এ `npx nx build <app>` চালাতে হবে এবং আপনার প্রজেক্টের output folder থেকে `COPY` করতে হবে। output-এর অবস্থান Nx configuration-এর উপর নির্ভর করে।

## ৫. Cluster তৈরি

শেখার জন্য **kind** (Kubernetes IN Docker) হালকা ও সহজ। এটি Docker container-কে node হিসেবে ব্যবহার করে। আগে Docker চালু থাকতে হবে।

```bash
# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/

# kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64
chmod +x kind && sudo mv kind /usr/local/bin/

kind create cluster --name demo
kubectl get nodes
```

kind cluster আপনার মেশিনের image সরাসরি দেখতে পায় না। তাই load করতে হয়:

```bash
kind load docker-image api-gateway:1.0 product-service:1.0 --name demo
```

## ৬. Manifest লেখা

**`k8s/namespace.yaml`**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
```

**`k8s/config.yaml`**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: gateway-config
  namespace: shop
data:
  PRODUCT_HOST: product-service
  PRODUCT_PORT: "3001"
```

**`k8s/product.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
  namespace: shop
spec:
  replicas: 2
  selector:
    matchLabels:
      app: product-service
  template:
    metadata:
      labels:
        app: product-service
    spec:
      containers:
        - name: product-service
          image: product-service:1.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3001
          readinessProbe:
            tcpSocket:
              port: 3001
            periodSeconds: 5
          livenessProbe:
            tcpSocket:
              port: 3001
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: 100m
              memory: 96Mi
            limits:
              memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: product-service
  namespace: shop
spec:
  selector:
    app: product-service
  ports:
    - port: 3001
      targetPort: 3001
```

**`k8s/gateway.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
  namespace: shop
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api-gateway
  template:
    metadata:
      labels:
        app: api-gateway
    spec:
      containers:
        - name: api-gateway
          image: api-gateway:1.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3000
          envFrom:
            - configMapRef:
                name: gateway-config
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: 100m
              memory: 96Mi
            limits:
              memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: api-gateway
  namespace: shop
spec:
  selector:
    app: api-gateway
  ports:
    - port: 80
      targetPort: 3000
```

### গুরুত্বপূর্ণ field

- `replicas`: কয়টি Pod থাকবে।
- `selector` ও `labels`: Deployment আর Service এই label দেখেই নিজের Pod চেনে। না মিললে Service কোনো Pod পাবে না।
- `readinessProbe`: Pod request নেওয়ার জন্য প্রস্তুত কি না। ব্যর্থ হলে Service সেখানে traffic পাঠায় না।
- `livenessProbe`: অ্যাপ সাড়া দিচ্ছে কি না। বারবার ব্যর্থ হলে container restart হয়।
- `requests`: Pod বসানোর সময় যতটা resource ধরে নেওয়া হয়। `limits`: সর্বোচ্চ সীমা; memory limit পার হলে container kill হয় (`OOMKilled`)।
- `port` হলো Service-এর port, `targetPort` হলো container-এর port।

### Secret (প্রয়োজন হলে)

```bash
kubectl create secret generic db-secret -n shop --from-literal=DATABASE_URL='এখানে-আপনার-url'
```

তারপর Deployment-এর `envFrom`-এ `- secretRef: { name: db-secret }` যোগ করুন। মনে রাখবেন, Secret-এর মান default অবস্থায় শুধু base64 encoded, encrypted নয়। আসল মান Git-এ রাখবেন না। বড় প্রজেক্টে HashiCorp Vault-এর মতো ব্যবস্থা ব্যবহার করা যায়।

## ৭. Deploy ও পরীক্ষা

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
kubectl get pods,svc -n shop
kubectl port-forward -n shop svc/api-gateway 8080:80
```

অন্য terminal-এ:

```bash
curl http://localhost:8080/products
```

**Self-healing দেখুন:**

```bash
kubectl get pods -n shop
kubectl delete pod -n shop <যেকোনো-product-pod-এর-নাম>
kubectl get pods -n shop -w
```

মুছে ফেলা Pod-এর বদলে সাথে সাথে নতুন একটি তৈরি হবে।

## ৮. Scaling ও load balancing

```bash
kubectl scale deployment product-service -n shop --replicas=4
```

**একটি গুরুত্বপূর্ণ সূক্ষ্ম বিষয়:** Kubernetes Service সাধারণত **connection অনুযায়ী** ভাগ করে, প্রতিটি request অনুযায়ী নয়। NestJS-এর TCP client একটি connection খুলে সেটি ধরে রাখে। তাই বারবার `curl` করলেও একটি gateway Pod থেকে একই `servedBy` আসতে পারে, এবং নতুন যোগ হওয়া Pod কোনো কাজ নাও পেতে পারে।

সমাধানের পথ:

- Queue বা broker ভিত্তিক transport (যেমন Kafka), যেখানে consumer group কাজ ভাগ করে
- gRPC বা অন্য দীর্ঘস্থায়ী connection-এর ক্ষেত্রে client-side load balancing অথবা service mesh

## ৯. Update ও rollback

কোড বদলানোর পর **নতুন tag** দিন:

```bash
docker build --build-arg APP=product -t product-service:1.1 .
kind load docker-image product-service:1.1 --name demo
kubectl set image deployment/product-service -n shop product-service=product-service:1.1
kubectl rollout status deployment/product-service -n shop
```

Kubernetes ধাপে ধাপে নতুন Pod চালু করে পুরনোগুলো বন্ধ করে। সমস্যা হলে:

```bash
kubectl rollout history deployment/product-service -n shop
kubectl rollout undo deployment/product-service -n shop
```

`set image` করলে YAML ফাইল বদলায় না। স্থায়ী রাখতে ফাইলেও tag বদলান।

ConfigMap বদলালে চলমান Pod নতুন environment variable পায় না:

```bash
kubectl rollout restart deployment/api-gateway -n shop
```

## ১০. Autoscaling (HPA)

HPA-র জন্য **metrics-server** লাগে। kind-এ এটি আলাদা করে বসাতে হয়, এবং শুধু local শেখার জন্য `--kubelet-insecure-tls` যোগ করতে হয়:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

kubectl autoscale deployment api-gateway -n shop --cpu=70% --min=2 --max=5
kubectl get hpa -n shop
```

গড় CPU ব্যবহার `requests`-এর ৭০%-এর বেশি হলে Pod বাড়বে, কমলে আবার কমবে।

## ১১. সমস্যা খুঁজে বের করা

```bash
kubectl get pods -n shop
kubectl describe pod -n shop <pod-নাম>      # নিচের Events অংশ দেখুন
kubectl logs -n shop <pod-নাম>
kubectl logs -n shop <pod-নাম> --previous   # crash হওয়া আগের container
kubectl get endpointslices -n shop          # Service কোন Pod পেয়েছে
kubectl exec -it -n shop <pod-নাম> -- sh
```

| অবস্থা | সম্ভাব্য কারণ |
|---|---|
| `ImagePullBackOff` / `ErrImagePull` | image-এর নাম ভুল, অথবা `kind load` করা হয়নি |
| `CrashLoopBackOff` | অ্যাপ চালু হয়েই বন্ধ হচ্ছে; log দেখুন |
| `Pending` | cluster-এ যথেষ্ট CPU বা memory নেই |
| `OOMKilled` | memory limit পার হয়েছে |
| Running কিন্তু `0/1` | readiness probe ব্যর্থ |

কাজ শেষে সব মুছে RAM ফাঁকা করতে:

```bash
kind delete cluster --name demo
```

## ১২. বাস্তব production-এ আর যা লাগবে

- **বাইরে থেকে প্রবেশ:** `port-forward` শুধু পরীক্ষার জন্য। Production-এ **Gateway API** ব্যবহার করুন। পুরনো অনেক tutorial-এ থাকা `ingress-nginx` controller ২০২৬ সালের মার্চে অবসরে গেছে, তাই নতুন প্রজেক্টে সেটি নেবেন না।
- **Registry:** image Docker Hub বা GitHub Container Registry-তে push করতে হবে।
- **Database:** শুরুতে managed database সহজ। Cluster-এর ভেতরে চালালে StatefulSet ও স্থায়ী storage লাগবে।
- **Monitoring:** Prometheus ও Grafana।
- **CI/CD:** push হলে image build, push ও deploy স্বয়ংক্রিয় করা।

## অনুশীলন

1. `product-service`-এ নতুন একটি product যোগ করে `1.1` হিসেবে deploy করুন, তারপর rollback করুন।
2. `gateway-config`-এ `PRODUCT_HOST` ভুল দিয়ে restart করুন এবং log থেকে কারণ বের করুন।
3. Service-এর `selector` ভুল করে `endpointslices`-এ কী হয় দেখুন।

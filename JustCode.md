# Kubernetes-এ NestJS Microservices (Docker + kind)

এই গাইডে দুটি service (`gateway` ও `product`) বানাবো, Docker image করবো, তারপর local Kubernetes cluster-এ চালিয়ে **self-healing, scaling, update/rollback** ও **auto scaling** দেখবো।

---

## ১. পুরো ব্যাপারটা এক নজরে

```text
Browser ──> api-gateway (HTTP) ──TCP──> product-service (TCP :3001)
             2টি Pod                      2টি Pod
```

| শব্দ | সহজ অর্থ |
|---|---|
| **Cluster** | Kubernetes চালানোর পুরো পরিবেশ |
| **kind** | Docker-এর ভেতরে cluster বানানোর tool |
| **Pod** | App চালানোর সবচেয়ে ছোট একক |
| **Deployment** | কতটি Pod থাকবে তা ঠিক রাখে |
| **Service** | Pod-গুলোর একটি স্থায়ী ঠিকানা |
| **ConfigMap** | Code-এর বাইরে রাখা setting |
| **Namespace** | আলাদা আলাদা ভাগ, এখানে `shop` |
| **HPA** | Load অনুযায়ী Pod বাড়ায়-কমায় |

---

## ২. Project setup

```bash
mkdir -p k8s-demo/src/gateway k8s-demo/src/product k8s-demo/k8s
cd k8s-demo
npm init -y
npm i @nestjs/common @nestjs/core @nestjs/microservices @nestjs/platform-express reflect-metadata rxjs
npm i -D typescript @types/node
npm pkg set scripts.build="tsc -p tsconfig.json"
npm pkg set scripts.start:gateway="node dist/gateway/main.js"
npm pkg set scripts.start:product="node dist/product/main.js"
```

### `tsconfig.json`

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

---

## ৩. Code

### `src/product/main.ts`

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

`servedBy: hostname()` দেখে বোঝা যায় **কোন Pod** উত্তর দিয়েছে।

### `src/gateway/main.ts`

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

---

## ৪. Local-এ test

`3000` ও `3001` port অন্য project-এ ব্যবহার হচ্ছে, তাই এখানে অন্য port দিচ্ছি।

```bash
npm run build
```

```bash
# Terminal 1
PORT=3002 npm run start:product

# Terminal 2
PORT=3005 PRODUCT_PORT=3002 npm run start:gateway

# Terminal 3
curl http://localhost:3005/products
```

Server (VM)-এ চালালে PC-র browser থেকে দেখতে **Windows PowerShell**-এ tunnel খোলো:

```powershell
ssh -L 3005:localhost:3005 ismail2@10.207.101.252
```

<img width="419" height="259" alt="Local test output" src="https://github.com/user-attachments/assets/d9c6cf47-3a57-437c-afce-0dba2080e996" />

---

## ৫. Docker image

### `Dockerfile`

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

Multi-stage build-এ শেষ image-এ শুধু দরকারি জিনিস থাকে, তাই ছোট হয়। একই `Dockerfile` থেকে `APP` বদলে দুটি image বানানো যায়।

### `.dockerignore`

```text
node_modules
dist
.git
*.log
```

### Docker install

```bash
sudo apt update
sudo apt install -y docker.io docker-buildx
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker
```

> ⚠️ `docker` group-এর user কার্যত root-এর সমান ক্ষমতা পায়।

### Image build

```bash
docker build --build-arg APP=gateway -t api-gateway:1.0 .
docker build --build-arg APP=product -t product-service:1.0 .
docker images
```

---

## ৬. Cluster তৈরি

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

Local image-গুলো cluster-এ পাঠাও:

```bash
kind load docker-image api-gateway:1.0 product-service:1.0 --name demo
```

---

## ৭. Kubernetes manifest

### `k8s/namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
```

### `k8s/config.yaml`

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

### `k8s/product.yaml`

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

### `k8s/gateway.yaml`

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

| Probe | কাজ |
|---|---|
| **readinessProbe** | Pod তৈরি না হওয়া পর্যন্ত traffic পাঠায় না |
| **livenessProbe** | Pod আটকে গেলে restart করে |

---

## ৮. Deploy ও Test

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
kubectl get pods -n shop -w
```

৪টি Pod `1/1 Running` হলে `Ctrl+C` দাও। তারপর:

```bash
kubectl port-forward -n shop svc/api-gateway 8080:80
```

PC-র **PowerShell**-এ আরেকটি tunnel:

```powershell
ssh -L 8081:localhost:8080 ismail2@10.207.101.252
```

Browser-এ: `http://localhost:8081/products`

<img width="577" height="291" alt="Cluster থেকে response" src="https://github.com/user-attachments/assets/1a2a82df-fd41-4505-8a89-1328fc41d764" />

---

## ৯. Self-healing

```bash
kubectl get pods -n shop
kubectl delete pod -n shop <pod-name>
kubectl get pods -n shop
```

মুছে ফেলা Pod-এর জায়গায় নিজে থেকেই নতুন Pod তৈরি হবে। Gateway যে Pod-এর সাথে যুক্ত ছিল সেটি মুছলে, refresh করলে `servedBy`-এ অন্য নাম আসবে।

<img width="761" height="160" alt="Self-healing" src="https://github.com/user-attachments/assets/058b66ee-b599-470a-bcd2-1f8046951a7f" />

---

## ১০. Scaling ও Load balancing

```bash
kubectl scale deployment product-service -n shop --replicas=4
kubectl get pods -n shop
```

<img width="783" height="211" alt="Scaling" src="https://github.com/user-attachments/assets/d65fe804-ec29-4b76-965c-aafc50795554" />

> ⚠️ **গুরুত্বপূর্ণ:** ৪টি Pod হলেও request সবগুলোতে সমানভাবে ভাগ হবে **না**। NestJS TCP client একবার connection খুলে সেটিই ব্যবহার করতে থাকে, আর Kubernetes Service ভাগ করে **connection** অনুযায়ী, request অনুযায়ী নয়। তাই refresh করলে সাধারণত একই `servedBy` দেখাবে। Request অনুযায়ী ভাগ করতে service mesh (যেমন Linkerd) বা client-side load balancing লাগে।

---

## ১১. Update ও Rollback

`src/product/main.ts`-এ `products` লাইনটি বদলাও:

```ts
products: [{ id: 1, name: 'iPhone', price: 120000 }, { id: 2, name: 'Samsung Galaxy', price: 100000 }],
```

নতুন terminal-এ:

```bash
docker build --build-arg APP=product -t product-service:1.1 .
kind load docker-image product-service:1.1 --name demo
kubectl set image deployment/product-service -n shop product-service=product-service:1.1
kubectl rollout status deployment/product-service -n shop
```

Browser refresh দাও।

<img width="566" height="329" alt="Update-এর পর response" src="https://github.com/user-attachments/assets/30c1be16-1740-4748-a9ef-954d21c3759d" />

সমস্যা হলে আগের version-এ ফিরে যাও:

```bash
kubectl rollout undo deployment/product-service -n shop
```

---

## ১২. Horizontal Pod Autoscaler (HPA)

HPA-র CPU তথ্যের জন্য **metrics-server** লাগে:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

kubectl patch deployment metrics-server -n kube-system --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

> `--kubelet-insecure-tls` শুধু local cluster-এর জন্য, production-এ নয়।

১ মিনিট পর:

```bash
kubectl top pods -n shop
```

CPU ও memory দেখালে ঠিক আছে।

<img width="784" height="155" alt="kubectl top pods" src="https://github.com/user-attachments/assets/d1a9ece2-692b-4287-92c0-228df93c066b" />

### HPA তৈরি

```bash
kubectl autoscale deployment api-gateway -n shop --cpu=70% --min=2 --max=5
kubectl get hpa -n shop -w
```

`-w` দেওয়া terminal-টি খোলা রাখো। পুরোনো `kubectl`-এ `--cpu=70%`-এর বদলে `--cpu-percent=70` লাগে।

### Load দাও (নতুন terminal)

```bash
kubectl run load -n shop --image=busybox:1.36 --restart=Never -- \
  /bin/sh -c "while true; do wget -qO- http://api-gateway/products >/dev/null; done"
```

CPU বাড়লে Pod বাড়তে পারে। একটি load Pod-এ না বাড়লে ভিন্ন নামে (`load2`) আরেকটি চালাও।

### Load বন্ধ করো

```bash
kubectl delete pod load -n shop
```

Load কমার পর Pod কমতে কয়েক মিনিট লাগে।

---

## ১৩. কাজ শেষে পরিষ্কার

```bash
kind delete cluster --name demo
```

Cluster মুছে গেলে RAM খালি হবে।

---

## ১৪. সমস্যা হলে

| সমস্যা | কী দেখবে |
|---|---|
| `ImagePullBackOff` | `kind load` করেছ কিনা, image tag ঠিক কিনা |
| Pod `0/1` | Port মিলছে কিনা, `kubectl describe pod <pod-name> -n shop` |
| `CrashLoopBackOff` | `kubectl logs <pod-name> -n shop` |
| HPA-তে `<unknown>` | metrics-server চালু কিনা |

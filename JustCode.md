#### SetUp
```bash
mkdir -p k8s-demo/src/gateway k8s-demo/src/product k8s-demo/k8s
cd k8s-demo
npm init -y
npm i @nestjs/common @nestjs/core @nestjs/microservices @nestjs/platform-express reflect-metadata rxjs
npm i -D typescript @types/node
```
---

#### `package.json`
```ts
{
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "start:gateway": "node dist/gateway/main.js",
    "start:product": "node dist/product/main.js"
  }
}
```
---

#### `tsconfig.json`
```ts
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

#### `src/product/main.ts`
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
    options: { host: '0.0.0.0', port: Number(process.env.PORT ?? 3002) },
  });
  app.enableShutdownHooks();
  await app.listen();
}
bootstrap();
```
---

#### `src/gateway/main.ts`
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
          port: Number(process.env.PRODUCT_PORT ?? 3005),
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

#### test
```bash
npm run build
npm run start:product
npm run start:gateway
curl http://localhost:3000/products
```
> jehetu amr port 3000,3001 onno project e ache tai ami nicher port diye kaj korbo
--- 

#### test
```bash
npm run build

# Terminal 1: product service
PORT=3002 npm run start:product

# Terminal 2: gateway
PORT=3005 PRODUCT_PORT=3002 npm run start:gateway

# Terminal 3: test
curl http://localhost:3005/products
```
> Powershell-
```bash
ssh -L 3005:localhost:3005 ismail2@10.207.101.252
```

<img width="419" height="259" alt="image" src="https://github.com/user-attachments/assets/d9c6cf47-3a57-437c-afce-0dba2080e996" />

---

#### `Dockerfile`
```ts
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
---

#### `.dockerignore`
```ts
node_modules
dist
.git
*.log
```
---

#### docker istall
```bash
sudo apt update
sudo apt install -y docker.io docker-buildx
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker
```
---

#### 
```bash
docker build --build-arg APP=gateway -t api-gateway:1.0 .
docker build --build-arg APP=product -t product-service:1.0 .
docker images
```
---

#### build Cluster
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
---

####
```bash
kind load docker-image api-gateway:1.0 product-service:1.0 --name demo
```
---

#### `k8s/namespace.yaml`
```ts
apiVersion: v1
kind: Namespace
metadata:
  name: shop
```
---

#### `k8s/config.yaml`
```ts
apiVersion: v1
kind: ConfigMap
metadata:
  name: gateway-config
  namespace: shop
data:
  PRODUCT_HOST: product-service
  PRODUCT_PORT: "3001"
```
---

#### `k8s/product.yaml`
```ts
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
---

#### `k8s/gateway.yaml`
```ts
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
---

#### Deploy & Test
```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
kubectl get pods,svc -n shop
kubectl port-forward -n shop svc/api-gateway 8080:80
```
---

#### 
```bash
kubectl get pods -n shop -w
```
> 4 ta Pod-i 1/1 Running hole Ctrl+C din. Tarpor:
```bash
kubectl port-forward -n shop svc/api-gateway 8080:80
```
> arekta terminal e
```bash
ssh -L 3005:localhost:3005 -L 8081:localhost:8080 ismail2@10.207.101.252
```
<img width="577" height="291" alt="image" src="https://github.com/user-attachments/assets/1a2a82df-fd41-4505-8a89-1328fc41d764" />

---

#### Self-healing
```bash
kubectl delete pod -n shop product-service-5dc8c5fc86-qmsjv
kubectl get pods -n shop
```
> Puran Pod er jaygay notun ekta nije theke toiri hobe. Browser refresh korle servedBy e onno naam ashbe.
<img width="761" height="160" alt="image" src="https://github.com/user-attachments/assets/058b66ee-b599-470a-bcd2-1f8046951a7f" />

---

#### Scaling & load balancing
```bash
kubectl scale deployment product-service -n shop --replicas=4
kubectl get pods -n shop
```
<img width="783" height="211" alt="image" src="https://github.com/user-attachments/assets/d65fe804-ec29-4b76-965c-aafc50795554" />

---

> code e change anbo-->
#### `src/product/main.ts`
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
      products: [{ id: 1, name: 'iPhone', price: 120000 }, { id: 2, name: 'Samsung Galaxy', price: 100000 }],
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
---

#### Update & rollback
> new terminal e daw.
```bash
docker build --build-arg APP=product -t product-service:1.1 .
kind load docker-image product-service:1.1 --name demo
kubectl set image deployment/product-service -n shop product-service=product-service:1.1
kubectl rollout status deployment/product-service -n shop
```
> browser refresh daw.
<img width="566" height="329" alt="image" src="https://github.com/user-attachments/assets/30c1be16-1740-4748-a9ef-954d21c3759d" />

---

#### Horizontal Pod Autoscaler (HPA)
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

kubectl patch deployment metrics-server -n kube-system --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```
> 1 min por daw
```bash
kubectl top pods -n shop
```
>CPU ar memory dekhale thik ache.
<img width="784" height="155" alt="image" src="https://github.com/user-attachments/assets/d1a9ece2-692b-4287-92c0-228df93c066b" />

---


#### HPA toiri korun
```bash
kubectl autoscale deployment api-gateway -n shop --cpu=70% --min=2 --max=5
kubectl get hpa -n shop -w
```
-w wala terminal ta khola rakhun.
---

#### Load din (notun terminal e)
```bash
kubectl run load -n shop --image=busybox:1.36 --restart=Never -- \
  /bin/sh -c "while true; do wget -qO- http://api-gateway/products >/dev/null; done"
```
---

#### Load bondho korun
```bash
kubectl delete pod load -n shop
```
---

#### kaj sheshe ram muche sob faka korte
```bash
kind delete cluster --name demo
```
---

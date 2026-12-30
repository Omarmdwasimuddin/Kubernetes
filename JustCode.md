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


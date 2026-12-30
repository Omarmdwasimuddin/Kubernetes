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

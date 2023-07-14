# Quick start

## Install SDK

```
$ npx run create-golem-tasks-app
$ cd myapp
$ npm run start-golem-node

```

## Simple logic

File src/demo-sum100.mjs

```js
import dispatcher from '@golem-sdk/tasks';

dispatcher({
   spliter: async (ctx) => {
       for (i=0; i<100; ++i) {
           output.pipeTask(i);
       }
   },
   executor: async (task) => task * 2,
   merger: async(results) => {
       let sum=0;
       for (const result of results) {
          sum+=result;
       }
       return sum;
}).then((sum100) => console.log('\sum{i=0}{100}{i*2} = ', sum100));

```

## Run on local machine

```
npm run run-tasks demo-sum100.mjs --budget 10GLM --backend local
```

## Run on golem

```
npm run run-tasks src/demo-sum100.mjs --budget 10GLM --backend golem-testnet
```




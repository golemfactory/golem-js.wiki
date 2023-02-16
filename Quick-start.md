Quick start


```js
import dispatcher from '@golem-tasks';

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



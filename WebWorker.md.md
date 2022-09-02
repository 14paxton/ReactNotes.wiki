## set content security file if needed
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; worker-src 'self' blob:;/>

## worker builder file
```javascript
//worker-builder.js
export default class WorkerBuilder extends Worker {
    constructor(worker) {
        super(worker);
        const code = worker.toString();
        const blob = new Blob([`(${code})()`]);
        return new Worker(URL.createObjectURL(blob));
    }
}
```

## handle worker messaging file
```javascript
//ppt.worker.js
// eslint-disable-next-line import/no-anonymous-default-export
export default () => {
    // eslint-disable-next-line no-restricted-globals
    self.onmessage = (message) => {
        postMessage("rebuild-ppt");
    };
};
```

## using working in compoenent
```javascript
//use relative path from document baseURL
// can be set in jsconfig.js
//{
/*  "compilerOptions": {
    "baseUrl": "src"
  },
  "include": ["src"]
}
*/

import Worker from "containers/pptx/util/ppt.worker"

const myWorker = new WorkerBuilder(Worker);



export const MyWorkerComponent = ()=>{
 
   useEffect(() => {
        myWorker.postMessage("table-resize")

    }, []);

    useEffect(() => {
        if (window.Worker) {
            myWorker.onmessage = (message) => {
                //do work
            };
        }
    }, []);

}
```
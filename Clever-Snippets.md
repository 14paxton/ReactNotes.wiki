## Print separate page from current page
<a href="https://gist.github.com/14paxton/8bf4b0df10a7c4add52c9d4d2da88879"> print pre-defined page </a>


## Working with Canvas to create image
https://github.com/14paxton/IFrameComponent/blob/main/CanvasFunctions.js

## Force an Update
    const [, updateState] = React.useState();
    const forceUpdate = React.useCallback(() => updateState({}), []);

## Add event listener to check if table loads
### add in component you are checking
 ```javascript
useEffect(() => {
        window.parent.postMessage({ action: 'tGrid-loaded' });
    }, []);
```

### and in other componenet
```javascript
     useEffect(() => {
        window.addEventListener('message', handleMessage);

        return () => {
            window.removeEventListener('message', handleMessage);
        };
    }, []);
```

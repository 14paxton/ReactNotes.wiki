## Print separate page from current page
<a href="https://gist.github.com/14paxton/8bf4b0df10a7c4add52c9d4d2da88879"> print pre-defined page </a>


## Working with Canvas to create image
https://github.com/14paxton/IFrameComponent/blob/main/CanvasFunctions.js

##Force an Update
    const [, updateState] = React.useState();
    const forceUpdate = React.useCallback(() => updateState({}), []);
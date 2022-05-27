## Mat table examples
https://github.com/14paxton/TableWithAsyncCall/tree/main

## Use ref to update table info in parent
`const updatePrivateGroupsTable = () => {
    if (privateGroupTableRef?.current) {
      privateGroupTableRef.current.onQueryChange();
    }
  };`
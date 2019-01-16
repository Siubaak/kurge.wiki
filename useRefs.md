```js
function component() {
  const refs = useRefs()
  useEffect(() => {
    refs.field.focus()
  }, [])
  return <input ref="field"/>
  /* ... */
}
```
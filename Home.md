### UseEffect
```
useEffect(() => {}, [])
```

useEffect is a react hook that checks for the state of an value. For example

```
useEffect(() => {}, [$stores])
```

In here, it is checking on state-change for the variable `$stores`

```
useEffect(() => {
  if(Array.isArray($stores)){ //MainEntrace
     loadStores()
  }
}, [$stores])
```
In the above snippet, it call `loadStores` only and only if the $store is available.



### Using Singleton Data

```
var response = {}
```

It is creating empty response variable such that we can store the data in it.

```
if (Array.isArray($company)) {
```

It is a condition to see if the variable $company is an array to not... if it is not that means no data is available and we can do a callback i.e. call API.
```
	response.data = $company
}
```
The reason why we use response.data is because we want to replicate such that we don't have change other logics in the below code.
```
else {
```
this is fall mechanism meaning if singleton is unable to provide the data we need, we will go to API can try to fetch ourselves
```
}
```

Logic:

Company > unit_id

unit name > camp_id

camp name > base_id

base name  > service_id
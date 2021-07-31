Welcome to the codestartdemo wiki!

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
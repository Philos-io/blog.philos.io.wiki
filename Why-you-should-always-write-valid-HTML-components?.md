
While working on a client project, we ran into a weird issue. Let's put together a simple scenario.

Take the code below:

```html
<body ng-app="philos">
	<philos-brand/>  
	<philos-menu/>
</body>
```

We have two simple directives. The directives are defined below:

```javascript
angular.module('philos', [])

.directive('philosMenu', function(){
	return {
		restrict: 'E',
		template: 'Philos Menu'
	};
})
.directive('philosBrand', function(){
	return {
		restrict: 'E',
		template: 'Philos Brand'
	};
})
```

The result would definitely look something like this:

```
Philos Brand Philos Menu
```

Sort of. :-1: 
For controller, there is one Interface ```Controller``` and one abstract class ```AbstractController```. Highly recommended user extends ```AbstractController``` and override ```onExecute(HttpServletRequest request, HttpServletResponse response)``` method.

```Java
onExecute(HttpServletRequest request, HttpServletResponse response) // business logic runs here

beforeExecute(HttpServletRequest request, HttpServletResponse response) // runs before onExecute. most time do validation/authentication 

afterExecute(HttpServletRequest request, HttpServletResponse response) // runs after onExecute
```

User has to override ```onExecute``` to implement his own logic. ```beforeExecute``` and ```afterExecute``` could left blank if not used.
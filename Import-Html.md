# Importing Variables into html

In your html file `${}` can be used to get variabled from the js file eg.
```
<h1>${this.foo}</h1>
```
To import the html file into the js file use
```
const html = unnamed.importHTML(__dirname + './filename.html', this)
```



## Note
Do not use `const` `let` or `var` when declaring variables to be used inside a html file instead use `this.` eg

```
const foo = "bar";
```
Can be converted to
```
this.foo = "bar";
```
this makes sure that the html file can acsess the variables
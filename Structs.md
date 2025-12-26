# Structs
[A struct](https://golang.org/ref/spec#Struct_types) is just a named collection of fields where you can store data.

Go’s structs are typed collections of fields. They’re useful for grouping data together to form records.
```go
type Rectangle struct {
	Width  float64
	Height float64
}
```
You can access the fields of a struct with the syntax of `Rectangle.Width`

Go’s structs are typed collections of fields. They’re useful for grouping data together to form records.
```go
type person struct {
    name string
    age  int
}
```

newPerson constructs a new person struct with the given name.
```go
func newPerson(name string) *person {
    p := person{name: name}
    p.age = 42
    return &p
}
```
> [!NOTE]
> Go is a garbage collected language; you can safely return a pointer to a local variable - it will only be cleaned up by the garbage collector when there are no active references to it.

`person{"Bob", 20}`
This syntax creates a new struct.

`person{name: "Alice", age: 30}`
You can name the fields when initializing a struct.

`person{name: "Fred"}`
Omitted fields will be zero-valued.

`&person{name: "Ann", age: 40`
An & prefix yields a pointer to the struct.

`newPerson("Jon")`
It’s idiomatic to encapsulate new struct creation in constructor functions.
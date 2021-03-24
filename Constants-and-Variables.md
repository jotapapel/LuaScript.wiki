**Variables** and **constants** work just as they do in regular Lua. But unlike regular Lua, LuaScript variables are hard typed.

So when you declare a variable in LuaScript you need to indicate the type. If you don't, the type of the variable will be set to the type of the value you assign it.

You can skip the type verification by declaring a variable with the type `any`.

### Variable types
Types are extracted via the `type` function. 

Lua has 6 types: _string_, _number_, _boolean_, _table_, _function_ and _userdata_; LuaScript adds 4 more: _enum_, _extension_, _class_ and _object_.

* `string` are string values like `"this is a string"`, `'this is also a string'` or `[[another string]]`
* `number` is for numeric values like `144`, `math.pi` or `0xa9`
* `boolean` can either be `true` or `false`
* `table` are plain old Lua tables
* `userdata` a raw memory area used in Lua.
* `function` are Lua functions

### Variable declarations
The `var` keyword declares new variables and the `let` keyword declares constants.
````
... {
	let test1 = false			// constant
	var test2: string = "hello world!"	// variable, string
	var test3 = 144				// variable, number
}
````

You can declare the value of a variable or you can initiate it with a generic value placing a `?` after the type. 
Generic init values are (following the same order stated above for types) `""`, `0`, `false`, `{}`, `function() end`, and an empty `enum`, `extension`, `class` or `object`.
````
... {
	var test1: table = {1, 3, 14}		// declared with value
	var test2: string?			// declared without value
}
````

Variable declarations of the same kind can be clustered together.
````
... {
	var layer: any?, width: number?, height: number?, backColor: table?
	let screenw = 320, screenh = 200
}
````

You can skip a variable type check including an exclamation mark `!` at the end of the expression, or using the `rawvar` function.
````
... {
	var test1: string?, test2 = 144, test3: boolean?
	
	func testFunc() {
		self.test1 = math.pi			// error: String expected, got number (var: test1)
		self.test2 = rawvar("some string")	// test2 is now a string
		self.test3 = {1, 3, 4}!
	}
}
````
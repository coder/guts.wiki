## Overview

1. <a href="#what">What Is `guts?</a>
2. <a href="#design">Design</a>




<a name="what" />

## What is `guts`?

`guts` is a tool to convert golang types to typescript for enabling a consistent type definition across the frontend and backend. It is intended to be called and customized as a library, rather than as a command line executable.

#### History of `guts`

Created by [Coder](https://github.com/coder/coder), it developed out of a need for consistent type definitions between the frontend and backend engineering teams. At the time, the tooling for type converting was more sparse, and we had opinions about the types that seemed to differ from the open source generators out there.

What started as a "how hard could it be to do it ourselves?", eventually landed us at `guts`.

`guts` handles some of our early mistakes right out of the gate in its design:
1. **No string manipulation!** Do not use `text/template` or string manipulation. Writing correct typescript is much easier with an AST
  - `guts` uses the typescript compiler directly to serialize the resulting typescript.
2. **Keep your opinions to yourself!** Golang's type system is a subset of typescript. A purist would think there is 1 solution, however since all type generators have enormous amounts of options, this is obviously not true.
  - `guts` attempts to translate the Go AST -> Typescript AST as pure as possible. From there, opinions can be selected al-la-carte with mutations.
  - Even the standard mappings, such as `time.Time` -> `string` are [opt-in](https://github.com/coder/gots/blob/3a30a32820290380371a293804964bab7329fc6f/config/mappings.go#L21-L41)
3. **Handle external packages**. At Coder, our package structure includes all API models in `codersdk` package. External references are sometimes included. To handle namespacing, these external references are explicitly included with [`IncludeReference`](https://github.com/coder/coder/blob/5957960369043502126f3988ae7dc788cdac4a1e/scripts/apitypings/main.go#L34-L47).

<a name="design" />

## Design

The overall flow is shown in the diagram below.

![Screenshot From 2025-05-16 08-57-19](https://github.com/user-attachments/assets/167c7e00-7e91-43a2-a2ac-01e409ecd288)

This code mirrors the diagram.

```golang
func ExampleNewGolangParser() {
	// 1. Go Parser
	gen, _ := guts.NewGolangParser()

	// 2. Configure
	_ = gen.IncludeGenerate("github.com/coder/guts/testdata/generics")
	
	gen.IncludeCustomDeclaration(config.StandardMappings())
	_ = gen.IncludeCustom(map[string]string{
		// To configure a custom type for a golang type, use the full package path.
		"github.com/coder/guts/testdata/generics.ExampleType": "string",
		// You can use golang type syntax to specify a type.
		"github.com/coder/guts/testdata/generics.AnotherExampleType": "map[string]*string",
	})
	
	// 3. TS AST
	ts, _ := gen.ToTypescript()

	// 4. Mutate
	ts.ApplyMutations(
		// Generates a constant which lists all enum values.
		config.EnumLists,
		// Adds 'readonly' to all interface fields.
		config.ReadOnly,
		// Adds 'export' to all top level types.
		config.ExportTypes,
	)

	// 5. Serialize
	output, _ := ts.Serialize()
	// Output is the typescript file text
	fmt.Println(output)
}
```

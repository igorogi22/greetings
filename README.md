# Greetings Module

A simple Go module that provides greeting functionality for use in other Go projects.

## Overview

This module contains a single function `Hello` that generates a personalized welcome message. It's designed to be imported and used in other Go applications.

## Installation

To use this module in your Go project, add it as a dependency:

```bash
go get igorogi22/greetings
```

## Usage

Import the module in your Go code:

```go
import "igorogi22/greetings"
```

### Functions

#### `Hello(name string) string`

Generates a personalized greeting message.

**Parameters:**
- `name` (string): The name of the person to greet

**Returns:**
- `string`: A formatted greeting message

**Example:**

```go
package main

import (
    "fmt"
    "igorogi22/greetings"
)

func main() {
    message := greetings.Hello("Alice")
    fmt.Println(message)
    // Output: Hi, Alice. Welcome!
}
```

## Module Information

- **Module Path:** `igorogi22/greetings`
- **Go Version:** 1.23.4
- **Package:** `greetings`

## License

This module is provided as-is for educational and development purposes.

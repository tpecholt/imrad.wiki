## Table of Contents

* [Introduction]()
* [Data Binding]()
  * [One-way binding]()
  * [Two-way binding]()
  * [Combined binding]()
  * [Binding into arrays]()
* [Events]()

<br>

## Introduction

To make the generated code dynamic ImRAD implements **data binding** and **events**. While other ImGui tools traditionally offered little to no support for this important functionality ImRAD was designed to support it since the beginning.

**Data binding** - a way to dynamically change widget state or to report widget state back to the program

**Event** - member function which will be called upon something happens (button click, text input character filter, window appearance...)

<br>

## Data Binding

**One-way binding** is changing a widget state by assigning an expression to one of its properties. For example `Button.size_x` can be set to a member variable so it can be changed programmatically. 

**Two-way binding** requires an l-value expression (such as variable reference). It allows for both programmatic widget state change and user interaction where the entered widget value is reported back to the program. An example of this is the `Input` widget value.

**Combined binding** allows for both types of expressions. ImRAD will try to determine if the entered expression is l-value or not and output the appropriate code. This can be useful for certain widgets which support both types (by providing multiple overloads)

The expression becomes a part of the generated `Draw()` method. That means it will be continuously evaluated during the widget drawing phase. The format of the binding expression depends on the property type:

* **other than string property** - the expression is a regular C++ expression. It may contain literals, variables, operators, function calls etc. For example

  `numRows + 1` is a valid `int` expression.

* **string property** - follows a `std::format` string rules but the argument values are placed directly inside the `{}` replacement fields. For example

  `List of all {showError ? "errors" : "notes"}` is a valid `const char[]` expression.

**Note**: ImRAD performs only basic expression checking. Incorrect binding expressions may cause the generated code to stop compiling.

### One-way binding

### Two-way binding

### Combined binding

`Selectable.selected` property

* Overload #1 accepts an l-value (pointer) to the `selected` data field. Selected state can be changed programmatically by assigning to the data field. Additionally after user interaction with the widget data field value will reflect the current state.

* Overload #2 accepts r-values for the `selected` property. That means the widget state can be programmatically changed but user interaction cannot directly changed it (unless we implement an Event as well). Let's say we have a settings dialog with categories denoted by several selectables and only one should be pushed according to the `activeCategory` field. For each Selectable we enter `selected` binding expression of the form `activeCategory==0`, `activeCategory==1`, ...

Generated code picks one of these overloads based on the type of the entered expression.


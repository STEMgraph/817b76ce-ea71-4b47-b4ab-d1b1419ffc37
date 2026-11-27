<!---
{
  "id": "817b76ce-ea71-4b47-b4ab-d1b1419ffc37",
  "teaches": "Cpp: nlohmann::json - Converting Your Own Types with to_json, from_json and Macros",
  "depends_on": [
    "ed11d6bf-81e7-49fc-b79d-6757d4152259"
  ],
  "author": "Stephan Bökelmann",
  "first_used": "2026-11-27",
  "keywords": [
    "C++",
    "JSON",
    "nlohmann/json",
    "to_json",
    "from_json",
    "NLOHMANN_DEFINE_TYPE_INTRUSIVE",
    "NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE",
    "NLOHMANN_JSON_SERIALIZE_ENUM",
    "serialization",
    "deserialization",
    "FetchContent",
    "g++"
  ]
}
--->

# Cpp: nlohmann::json - Converting Your Own Types with to_json, from_json and Macros

> In this exercise you teach `nlohmann::json` to convert your own structs and classes to and from JSON: first by hand with `to_json` and `from_json`, then with the macros `NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE` and `NLOHMANN_DEFINE_TYPE_INTRUSIVE`, with an enum, with a nested class and a `std::vector` of objects read from a file. At the end you see what happens when keys are missing or have the wrong type. No `sudo` is required.

## Introduction

In the previous exercise you read values out of a `json` document one by one. An application usually wants more: a JSON object should become an object of **your** class, and the other way round. That is serialization and deserialization in the object-oriented sense, and the library supports it with two conventions:

```c++
void to_json(json& j, const T& value);     // T -> json
void from_json(const json& j, T& value);   // json -> T
```

If these two functions exist in the namespace of `T`, then `json j = value;` and `T value = j.get<T>();` work, and so does everything built on top of that: `std::vector<T>`, `std::map<std::string, T>`, `std::optional<T>` and nested types need no extra code. For plain structs the two functions are boilerplate, so the library provides **macros** that generate them from a list of member names:

| Macro | Where it goes | Missing key on `get<T>()` |
|---|---|---|
| `NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE(T, a, b)` | outside the type, in its namespace | exception |
| `NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE_WITH_DEFAULT(T, a, b)` | outside the type | member keeps the value of a default-constructed `T` |
| `NLOHMANN_DEFINE_TYPE_INTRUSIVE(T, a, b)` | inside the class (can reach private members) | exception |
| `NLOHMANN_DEFINE_TYPE_INTRUSIVE_WITH_DEFAULT(T, a, b)` | inside the class | member keeps the default value |

Enums are mapped to strings with `NLOHMANN_JSON_SERIALIZE_ENUM`. The member names become the JSON keys **verbatim**, which you will see in Task 3.

You need `cmake` (3.16 or newer), `make`, `g++` and network access for the configure step.

### 1.1) Further Readings and Other Sources

* [nlohmann/json: arbitrary type conversions](https://json.nlohmann.me/features/arbitrary_types/)
* [nlohmann/json: macros for type conversion](https://json.nlohmann.me/features/macros/)
* [STEMgraph: nlohmann::json - Parsing, Access, Type Checks and Exceptions](https://github.com/STEMgraph/ed11d6bf-81e7-49fc-b79d-6757d4152259)
* [STEMgraph: Using nlohmann::json with CMake and FetchContent](https://github.com/STEMgraph/0be18af8-da4b-4f82-810c-23e7866a15cd)

## Tasks

### Task 1: By hand, with `to_json` and `from_json`

```bash
mkdir -p ~/json-types/src && cd ~/json-types
```

```cmake
# file: CMakeLists.txt
cmake_minimum_required(VERSION 3.16)
project(JsonTypes VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

include(FetchContent)
FetchContent_Declare(
  json
  GIT_REPOSITORY https://github.com/nlohmann/json.git
  GIT_TAG v3.12.0
)
FetchContent_MakeAvailable(json)

# one small program per task: add_demo(<name>) builds src/<name>.cpp
function(add_demo name)
  add_executable(${name} src/${name}.cpp)
  target_link_libraries(${name} PRIVATE nlohmann_json::nlohmann_json)
  target_compile_options(${name} PRIVATE -Wall -Wextra)
endfunction()

add_demo(point)
```

For the next tasks you add one `add_demo(...)` line each. The first program:

```c++
// file: src/point.cpp
#include <iostream>
#include <vector>
#include <nlohmann/json.hpp>

using json = nlohmann::json;

struct Point {
    double x = 0.0;
    double y = 0.0;
};

// Serialization: C++ object -> json
void to_json(json& j, const Point& p) {
    j = json{{"x", p.x}, {"y", p.y}};
}

// Deserialization: json -> C++ object
void from_json(const json& j, Point& p) {
    j.at("x").get_to(p.x);
    j.at("y").get_to(p.y);
}

int main() {
    Point p{1.5, -2.0};
    json j = p;                          // calls to_json
    std::cout << j << "\n";

    Point q = j.get<Point>();            // calls from_json
    std::cout << "x=" << q.x << " y=" << q.y << "\n";

    std::vector<Point> path{{0, 0}, {1, 1}, {2, 4}};
    json jp = path;                      // containers work without extra code
    std::cout << jp << "\n";
    auto back = jp.get<std::vector<Point>>();
    std::cout << back.size() << " points, last y=" << back.back().y << "\n";
    return 0;
}
```

```bash
cmake -S . -B build
cmake --build build
./build/point
```

Expected output:

```
{"x":1.5,"y":-2.0}
x=1.5 y=-2
[{"x":0.0,"y":0.0},{"x":1.0,"y":1.0},{"x":2.0,"y":4.0}]
3 points, last y=4
```

`json j = p;` finds `to_json` by argument-dependent lookup, which is why both functions must live in the namespace of `Point` (here the global one). `get_to` writes the value into an existing variable. Note that `from_json` uses `at()`: a missing key throws instead of silently creating something. Which behaviour would you get with `operator[]`?

Add a third member `std::string label` to `Point` and change the two functions. Run again and check the JSON.

### Task 2: Macro, enum and a list of objects from a file

Add `add_demo(cars)` and create the input file `cars.json`:

```json
[
  {"brand": "Mercedes", "model": "E500", "year": 2023, "price": 80000, "fuel": "petrol"},
  {"brand": "BMW", "model": "X5", "year": 2022, "price": 60000, "fuel": "diesel"},
  {"brand": "Tesla", "model": "3", "year": 2023, "price": 45000, "fuel": "electric"}
]
```

```c++
// file: src/cars.cpp
#include <fstream>
#include <iostream>
#include <string>
#include <vector>
#include <nlohmann/json.hpp>

using json = nlohmann::json;

enum class Fuel { petrol, diesel, electric };
NLOHMANN_JSON_SERIALIZE_ENUM(Fuel, {
    {Fuel::petrol, "petrol"},
    {Fuel::diesel, "diesel"},
    {Fuel::electric, "electric"},
})

struct Car {
    std::string brand;
    std::string model;
    int year = 0;
    int price = 0;
    Fuel fuel = Fuel::petrol;
};
// non-intrusive: the struct itself stays untouched
NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE_WITH_DEFAULT(Car, brand, model, year, price, fuel)

int main() {
    std::ifstream in("cars.json");
    if (!in.is_open()) {
        std::cerr << "cannot open cars.json\n";
        return 1;
    }
    std::vector<Car> cars = json::parse(in).get<std::vector<Car>>();

    int sum = 0;
    for (const auto& c : cars) {
        std::cout << c.brand << " " << c.model << " (" << c.year << "): " << c.price << " EUR\n";
        sum += c.price;
    }
    std::cout << "total value: " << sum << " EUR\n";

    cars.push_back(Car{"Audi", "A4", 2021, 38000, Fuel::diesel});
    std::ofstream out("cars_out.json");
    out << json(cars).dump(2) << "\n";
    std::cout << "wrote " << cars.size() << " cars to cars_out.json\n";
    return 0;
}
```

```bash
cmake -S . -B build
cmake --build build
./build/cars
cat cars_out.json
```

Expected output of the program:

```
Mercedes E500 (2023): 80000 EUR
BMW X5 (2022): 60000 EUR
Tesla 3 (2023): 45000 EUR
total value: 185000 EUR
wrote 4 cars to cars_out.json
```

One macro line replaces two functions. `json::parse(in).get<std::vector<Car>>()` converts the whole array at once. The enum `Fuel` is written as `"petrol"`, `"diesel"`, `"electric"` instead of a number. What happens with `"fuel": "hydrogen"` in the input file? Try it. (The library documentation says that unknown values are mapped to the first entry of the list. Which entry is that here, and why is this a silent source of errors?)

Extend the program: print only the electric cars, or sort the vector by price with `std::sort` and a lambda before writing it.

### Task 3: Intrusive macro, private members and nested types

Add `add_demo(owner)`:

```c++
// file: src/owner.cpp
#include <iostream>
#include <string>
#include <vector>
#include <nlohmann/json.hpp>

using json = nlohmann::json;

struct Car {
    std::string brand;
    int price = 0;
};
NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE(Car, brand, price)

class Owner {
public:
    Owner() = default;   // needed: from_json default-constructs the object first
    Owner(std::string name, std::vector<Car> cars)
        : name_(std::move(name)), cars_(std::move(cars)) {}

    const std::string& name() const { return name_; }
    const std::vector<Car>& cars() const { return cars_; }

    // intrusive: inside the class, so private members are reachable
    NLOHMANN_DEFINE_TYPE_INTRUSIVE(Owner, name_, cars_)

private:
    std::string name_;
    std::vector<Car> cars_;
};

int main() {
    Owner ada{"Ada", {{"BMW", 60000}, {"Tesla", 45000}}};
    json j = ada;
    std::cout << j.dump(2) << "\n";

    Owner copy = j.get<Owner>();
    std::cout << copy.name() << " owns " << copy.cars().size() << " cars\n";
    return 0;
}
```

```bash
cmake -S . -B build
cmake --build build
./build/owner
```

Expected output:

```
{
  "cars_": [
    {
      "brand": "BMW",
      "price": 60000
    },
    {
      "brand": "Tesla",
      "price": 45000
    }
  ],
  "name_": "Ada"
}
Ada owns 2 cars
```

Three observations:

* The macro inside the class can access the private members, so the class needs no public data and no extra friend declarations.
* The macro uses the member names as keys. The trailing underscores of `name_` and `cars_` end up in the JSON. If the format is fixed from outside (a file format, a network protocol), write `to_json` and `from_json` by hand and choose the keys yourself. Try it for `Owner` with the keys `name` and `cars`.
* `from_json` first default-constructs the object and then fills the members. Delete the line `Owner() = default;` and compile again: the error message is long, but its core is "no matching function for call to `get<Owner>()`". A type without a default constructor needs a different way, see the library documentation on `adl_serializer`.

### Task 4: When the data does not fit

Add `add_demo(failures)`:

```c++
// file: src/failures.cpp
#include <iostream>
#include <string>
#include <nlohmann/json.hpp>

using json = nlohmann::json;

struct Strict {
    std::string brand;
    int year = 0;
};
NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE(Strict, brand, year)

struct Lenient {
    std::string brand;
    int year = 1999;
};
NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE_WITH_DEFAULT(Lenient, brand, year)

int main() {
    json partial = {{"brand", "Audi"}};            // "year" is missing
    json wrong   = {{"brand", "Audi"}, {"year", "last year"}};

    try {
        Strict s = partial.get<Strict>();
        std::cout << s.brand << " " << s.year << "\n";
    } catch (const json::exception& e) {
        std::cout << "Strict, missing key : " << e.what() << "\n";
    }

    Lenient l = partial.get<Lenient>();
    std::cout << "Lenient, missing key: " << l.brand << " " << l.year << "\n";

    try {
        Lenient l2 = wrong.get<Lenient>();
        std::cout << l2.brand << "\n";
    } catch (const json::exception& e) {
        std::cout << "Lenient, wrong type : " << e.what() << "\n";
    }

    // a key that is not part of the macro list is simply ignored
    json extra = {{"brand", "Audi"}, {"year", 2020}, {"colour", "red"}};
    Strict e = extra.get<Strict>();
    std::cout << "extra key ignored   : " << e.brand << " " << e.year << "\n";
    return 0;
}
```

```bash
cmake -S . -B build
cmake --build build
./build/failures
```

Expected output:

```
Strict, missing key : [json.exception.out_of_range.403] key 'year' not found
Lenient, missing key: Audi 1999
Lenient, wrong type : [json.exception.type_error.302] type must be number, but is string
extra key ignored   : Audi 2020
```

* A missing key makes the plain macro throw `out_of_range` (403). With the `_WITH_DEFAULT` variant the member keeps the value it has in a default-constructed object, here `1999`.
* A value of the wrong type throws `type_error` (302) with both variants: the default only helps for **missing** keys.
* A key in the JSON that is not in the macro list is ignored.

Decide for the `Car` from Task 2: should a missing `price` be an error, or default to `0`? What is the cost of each choice for an application that sells cars?

## Questions

- Which two functions make a type convertible to and from `json`, and where must they be defined so that they are found?
- What is the difference between `NLOHMANN_DEFINE_TYPE_INTRUSIVE` and `NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE`? Which one do you use for a class with private members?
- Why does the JSON for `Owner` contain `name_` and not `name`, and how would you change that?
- What does the `_WITH_DEFAULT` variant change, and what does it not change?
- Why does `get<Owner>()` not compile without a default constructor?
- How is an `enum class` represented in JSON, and what happens with a string that is not in the list?
- Why do `std::vector<Car>` and `std::map<std::string, Car>` work without any additional code?

## Advice

Keep the JSON representation of a type in one place, next to the type: one macro line or one pair of functions. Everything else in the program then works with `Car` objects and never with `j["price"]`, and the checks for missing keys and wrong types happen at one single point: the call of `get<T>()`. Decide deliberately which fields are required and which have defaults, and wrap the conversion in a `try` block at the place where the file is read. For file formats that outlive a program version, prefer hand-written conversion functions or a version key in the document: renaming a member must not silently break old files.

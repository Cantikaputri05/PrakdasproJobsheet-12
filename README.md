# JOBSHEET 12 - FUNCTIONS 1 (FUNGSI 1)

## Identitas Mahasiswa:

* **Nama:** Cantika Putri Fauzan
* **NIM:** 264107020237
* **Kelas / No. Presensi:** 1I / 05

---

## 1: TUJUAN PRAKTIKUM

The following are the objectives of this practical session:

1. Students are able to understand how to use `static` functions in Java with parameters and return values.
2. Students are able to write programs using `static` functions and execute those functions.
3. Students are able to use `varargs` parameters and compare programs written with and without functions.

---

## 2: PRAKTIKUM

> Keterangan: `AttendanceNo` pada nama class/function diganti dengan nomor presensi **05**. Contoh: `CafeAttendanceNo` menjadi `Cafe05`.

### 2.1 PERCOBAAN 1 - Creating a Function Without Parameters 

```java
public class Cafe05 {
    public static void Menu() {
        System.out.println("===== CAFE RESTAURANT MENU =====");
        System.out.println("1. Black Coffee - Rp 15,000");
        System.out.println("2. Cappuccino - Rp 20,000");
        System.out.println("3. Latte - Rp 22,000");
        System.out.println("4. Teh Tarik - Rp 12,000");
        System.out.println("5. Toast - Rp 10,000");
        System.out.println("6. Fried Noodles - Rp 18,000");
        System.out.println("================================");
        System.out.println("Please choose the menu you would like.");
    }

    public static void main(String[] args) {
        Menu();
    }
}
```

**Output:**

> <img width="307" height="163" alt="Screenshot 2026-12-14 225724" src="https://github.com/user-attachments/assets/edbca1ff-4a0f-4a8b-8c17-24f370b48d3a" />


#### Questions

**1. Does a function without parameters always have to be of type `void`? Explain, then give one example of a parameterless function that returns a value.**

No. `void` only means that the function returns nothing. "Without parameters" and "without a return value" are two independent things: a function may take no input but still return a value. Example:

```java
public static int menuCount() {
    return 6;
}
```

Usage: `int total = menuCount();` will store `6` in `total`.

**2. Call `Menu()` three times, then compare it with writing the statements directly in `main` three times. How many lines? What are the benefits of functions?**

```java
public static void main(String[] args) {
    Menu();
    Menu();
    Menu();
}
```

| Approach | Lines written |
|---|---|
| With function | 11 lines (function `Menu`) + 5 lines (`main` with 3 calls) = **16 lines** |
| Without function | 9 `println` x 3 = 27 lines + 2 lines for `main` = **29 lines** |

Benefits of functions:
- **Reusability**: written once, called many times.
- **Shorter code** and easier to read.
- **Easier maintenance**: if the menu changes (e.g. a price), we only edit it in one place.
- **Modular**: each function has one clear job, so it is easier to test and debug.

**3. Remove the `static` keyword from `Menu()`. What error appears and why?**

Error message:

```
non-static method Menu() cannot be referenced from a static context
```

Reason: `main` is `static`, so it belongs to the class and runs without any object being created. A non-static method belongs to an **object** (instance), so it can only be called through an object. Without `static`, we would need to create an object first, for example `new Cafe05().Menu();`.

**4. Move `Menu()` below `main`. Does the result change? Describe the execution flow and explain why the order of functions does not matter.**

The result **does not change**; the menu is still displayed.

Execution flow:
1. The JVM loads the class `Cafe05`.
2. The JVM looks for the entry point `public static void main(String[] args)` and starts executing from there.
3. Inside `main`, the statement `Menu();` is reached, so the program jumps to the `Menu()` function.
4. Every `println` inside `Menu()` is executed from top to bottom, so the menu is displayed on the screen.
5. After the last line of `Menu()`, the program returns to `main`.
6. There are no more statements in `main`, so the program ends.

The order of writing does not matter because the compiler reads the whole class first and registers all functions in it. The execution order is not decided by where the functions are written, but by **where the program starts (`main`)** and **the order in which functions are called**.

---

### 2.2 PERCOBAAN 2 - Creating a Function With Parameters

```java
public static void Menu(String customerName, boolean isMember) {
    System.out.println("Welcome, " + customerName + "!");

    if (isMember) {
        System.out.println("You are a member, enjoy 10% off every purchase!");
    }

    System.out.println("===== CAFE RESTAURANT MENU =====");
    System.out.println("1. Black Coffee - Rp 15,000");
    System.out.println("2. Cappuccino - Rp 20,000");
    System.out.println("3. Latte - Rp 22,000");
    System.out.println("4. Teh Tarik - Rp 12,000");
    System.out.println("5. Toast - Rp 10,000");
    System.out.println("6. Fried Noodles - Rp 18,000");
    System.out.println("================================");
    System.out.println("Please choose the menu you would like.");
}

public static void main(String[] args) {
    Menu("Andi", true);
}
```

**Output:**

> <img width="355" height="141" alt="Screenshot 2026-12-14 230036" src="https://github.com/user-attachments/assets/097b44a3-53c5-46c8-91a0-f101b78e86bf" />

#### Questions

**1. What is the purpose of parameters? How do the values passed from `main` affect the output?**

Parameters let a function **receive input** from the caller, so the same function can produce different results depending on the data given, without being rewritten.

- `customerName` controls the name in the greeting: `Welcome, Andi!` vs `Welcome, Budi!`.
- `isMember` controls the `if` condition: when `true`, the line "You are a member, enjoy 10% off..." is displayed; when `false`, that line is skipped.

| Call | Output difference |
|---|---|
| `Menu("Andi", true)` | `Welcome, Andi!` + member discount message + menu |
| `Menu("Budi", false)` | `Welcome, Budi!` + menu only (no member message) |

**2. Difference between a parameter and an argument.**

- **Parameter** = the variable written in the function **declaration**, a placeholder for the input: `customerName` and `isMember` in `Menu(String customerName, boolean isMember)`.
- **Argument** = the actual **value** given when the function is **called**: `"Andi"` and `true` in `Menu("Andi", true)`.

When the call runs, `"Andi"` is copied into `customerName` and `true` is copied into `isMember`.

**3. Try `Menu()` and `Menu(true, "Andi")`. Write down the errors and the rules for arguments.**

`Menu()`:
```
method Menu in class Cafe05 cannot be applied to given types;
  required: String,boolean
  found:    no arguments
  reason: actual and formal argument lists differ in length
```

`Menu(true, "Andi")`:
```
incompatible types: boolean cannot be converted to String
```


Rules for arguments:
1. The **number** of arguments must be the same as the number of parameters.
2. The **data type** of each argument must match (or be compatible with) the parameter's type.
3. The **order** of arguments must follow the order of the parameters.

**4. Modify the program (visitHour, Scanner, test).**

```java
import java.util.Scanner;

public class Cafe05 {
    public static void Menu(String customerName, boolean isMember, int visitHour) {
        System.out.println("Welcome, " + customerName + "!");

        if (isMember) {
            System.out.println("You are a member, enjoy 10% off every purchase!");
        }

        if (visitHour >= 14 && visitHour <= 16) {
            System.out.println("Happy Hour! 20% discount on all drinks");
        }

        System.out.println("===== CAFE RESTAURANT MENU =====");
        System.out.println("1. Black Coffee - Rp 15,000");
        System.out.println("2. Cappuccino - Rp 20,000");
        System.out.println("3. Latte - Rp 22,000");
        System.out.println("4. Teh Tarik - Rp 12,000");
        System.out.println("5. Toast - Rp 10,000");
        System.out.println("6. Fried Noodles - Rp 18,000");
        System.out.println("================================");
        System.out.println("Please choose the menu you would like.");
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter customer name: ");
        String name = sc.nextLine();
        System.out.print("Is a member? (y/n): ");
        boolean isMember = sc.next().equalsIgnoreCase("y");
        System.out.print("Enter visit hour (0-23): ");
        int visitHour = sc.nextInt();

        Menu(name, isMember, visitHour);
    }
}
```

**Test (Budi, member, 15:00):**

```
Enter customer name: Budi
Is a member? (y/n): y
Enter visit hour (0-23): 15
Welcome, Budi!
You are a member, enjoy 10% off every purchase!
Happy Hour! 20% discount on all drinks
===== CAFE RESTAURANT MENU =====
...
```

> <img width="345" height="140" alt="Screenshot 2026-12-14 230303" src="https://github.com/user-attachments/assets/4e1e57ca-ea02-4369-b8b0-ceea08b9690e" />


**5. Output of `changeName()` and explanation.**

Output:
```
Inside the function: Guest
In main: Andi
```

The parameter `name` in `changeName()` is a **separate local variable** that only receives a **copy** of the value of the argument. Java is *pass-by-value*: assigning `name = "Guest"` changes only the local copy inside the function, not the `name` variable in `main`. Therefore a parameter is **not the same** as a variable in `main`; they only share the same name, but they live in different scopes and are stored separately.

---

### 2.3 PERCOBAAN 3 - Creating a Function with a Return Value

```java
import java.util.Scanner;

public class Cafe05 {
    public static void Menu(String customerName, boolean isMember, int visitHour) {
        // (sama seperti Percobaan 2 nomor 4)
    }

    public static int calculateTotalPrice05(int menuChoice, int itemCount) {
        int[] itemPrices = {15000, 20000, 22000, 12000, 10000, 18000};

        int totalPrice = itemPrices[menuChoice - 1] * itemCount;
        return totalPrice;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Menu("Andi", true, 10);

        System.out.print("\nEnter the menu number you want to order: ");
        int menuChoice = sc.nextInt();
        System.out.print("Enter the number of items you want to order: ");
        int itemCount = sc.nextInt();

        int totalPayment = calculateTotalPrice05(menuChoice, itemCount);

        System.out.println("Total price for your order: Rp" + totalPayment);
    }
}
```

**Output**:

> <img width="320" height="69" alt="Screenshot 2026-12-14 230829" src="https://github.com/user-attachments/assets/1e519463-da54-442d-ad55-216324d673a0" />


#### Questions

**1. Return type, parameters, and when a function needs a return value.**

- Return type: `int`.
- Parameters:
  - `menuChoice` (`int`): the menu number chosen (1-6), used as `menuChoice - 1` to pick the price from the array.
  - `itemCount` (`int`): the number of portions ordered.
- `Menu()` is `void`: it only **displays** something and returns nothing to the caller.
- A function needs a **return value** when the caller needs the result for further use (stored in a variable, calculated again, compared, etc.), such as a total price. A function does **not** need one when it only performs an action (printing, displaying a menu) with no result to hand back.

**2. Experiments with return.**

| Experiment | Result |
|---|---|
| a. Call `calculateTotalPrice05(...)` without storing the result | **No error.** The returned value is simply discarded. |
| b. Delete `return totalPrice;` | **Compile error:** `missing return statement` |

Conclusion: a function with a non-void return type **must** return a value of that type on every possible path, otherwise it fails to compile. However, the caller is **not obliged** to use/store the returned value.

**3. Menu number 7 and 0, then modification.**

Error:
```
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 6 out of bounds for length 6   (menu 7)
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index -1 out of bounds for length 6  (menu 0)
```

Cause: the array `itemPrices` has only 6 elements (valid index 0-5). Menu 7 becomes index `7 - 1 = 6` and menu 0 becomes index `0 - 1 = -1`, both outside the array.

Modified `main` (multiple menu items + validation + grand total + discount from question 4):

```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    Menu("Budi", true, 10);

    int grandTotal = 0;

    while (true) {
        System.out.print("\nEnter the menu number (0 to finish): ");
        int menuChoice = sc.nextInt();

        if (menuChoice == 0) {
            break;
        }
        if (menuChoice < 1 || menuChoice > 6) {
            System.out.println("Menu not available");
            continue;
        }

        System.out.print("Enter the number of items you want to order: ");
        int itemCount = sc.nextInt();

        int subtotal = calculateTotalPrice05(menuChoice, itemCount);
        System.out.println("Subtotal: Rp" + subtotal);
        grandTotal += subtotal;
    }

    System.out.println("\nGrand total: Rp" + grandTotal);
}
```

**4. Function `calculateDiscount`.**

```java
public static int calculateDiscount(int total, String promoCode, boolean isMember) {
    int percent = 0;

    if (promoCode.equals("DISCOUNT50")) {
        percent = 50;
    } else if (promoCode.equals("DISCOUNT30")) {
        percent = 30;
    } else {
        System.out.println("Invalid promo code");
    }

    if (isMember) {
        percent += 10; // additional 10% for members
    }

    return total * percent / 100; // multiply first, then divide
}
```

Added to the end of `main` (after the loop):

```java
System.out.print("Enter promo code: ");
String promoCode = sc.next();

int discount = calculateDiscount(grandTotal, promoCode, true);
int totalToPay = grandTotal - discount;

System.out.println("Total price   : Rp" + grandTotal);
System.out.println("Discount      : Rp" + discount);
System.out.println("Total to pay  : Rp" + totalToPay);
```

Hint explanation: `total * percent / 100` is calculated left to right, so the multiplication happens first and the result is not truncated. If written as `total * (percent / 100)`, then `percent / 100` is integer division (e.g. `30 / 100 = 0`), so the discount would always be 0.

Test: menu 3 x 2 (Rp44,000) + menu 1 x 1 (Rp15,000), promo `DISCOUNT30`, member:

```
Total price   : Rp59000
Discount      : Rp23600     (30% + 10% = 40%)
Total to pay  : Rp35400
```
> <img width="350" height="139" alt="Screenshot 2026-12-14 231523" src="https://github.com/user-attachments/assets/5cec271c-5a92-4da4-af36-909e3a21cf41" />


---

### 2.4 PERCOBAAN 4 - Varargs Functions


```java
public class CafeVisitors05 {
    static void listVisitors(String... visitorNames) {
        System.out.println("Visitor Name List:");
        for (int i = 0; i < visitorNames.length; i++) {
            System.out.println("- " + visitorNames[i]);
        }
    }

    public static void main(String[] args) {
        listVisitors("Ali", "Budi", "Citra");
        listVisitors("Andi");
        listVisitors("Doni", "Eti", "Fahmi", "Galih");
    }
}
```

**Output:**

```
Visitor Name List:
- Ali
- Budi
- Citra
Visitor Name List:
- Andi
Visitor Name List:
- Doni
- Eti
- Fahmi
- Galih
```

> <img width="263" height="147" alt="Screenshot 2026-12-14 231708" src="https://github.com/user-attachments/assets/4598727e-12fd-4e11-b6b3-017b1a8de499" />


#### Questions

**1. Meaning of `String... visitorNames`.**

The `...` notation is **varargs** (variable-length arguments): the function can receive **zero or more** `String` arguments (any number). `listVisitors()` with no arguments is **not** a compile-time error and **not** a run-time error; the program still runs, because `visitorNames` becomes an empty array (`length = 0`). Output:

```
Visitor Name List:
```

(only the title is shown, with no names).

**2. `visitorNames` is treated as an array.**

a. Using a for-each loop:

```java
static void listVisitors(String... visitorNames) {
    System.out.println("Visitor Name List:");
    for (String name : visitorNames) {
        System.out.println("- " + name);
    }
}
```

b. Passing an array:

```java
String[] guests = {"Ali", "Budi", "Citra"};
listVisitors(guests);
```

The output is the same as `listVisitors("Ali", "Budi", "Citra")`.

Conclusion: a varargs parameter is **internally an array** (`String[]`). It can be accessed with `.length`, indexes, and for-each, and we may pass an existing array directly as the argument.

**3. Varargs parameter order.**

```java
static void listVisitors(int tableNumber, String... visitorNames) {
    System.out.println("Table number: " + tableNumber);
    System.out.println("Visitor Name List:");
    for (String name : visitorNames) {
        System.out.println("- " + name);
    }
}
```

| Declaration | Result |
|---|---|
| a. `(String... visitorNames, int tableNumber)` | Compile error: `varargs parameter must be the last parameter` |
| b. `(String... visitorNames, int... tableNumber)` | Compile error: `varargs parameter must be the last parameter` |

Two rules:
1. A varargs parameter **must be the last** parameter in the parameter list.
2. A function can only have **one** varargs parameter.

**4. `calculateTotalPurchase(int... prices)`.**

```java
static int calculateTotalPurchase(int... prices) {
    int total = 0;
    for (int price : prices) {
        total += price;
    }
    return total;
}

public static void main(String[] args) {
    System.out.println("1 item : Rp" + calculateTotalPurchase(15000));
    System.out.println("3 items: Rp" + calculateTotalPurchase(15000, 20000, 22000));
    System.out.println("5 items: Rp" + calculateTotalPurchase(15000, 20000, 22000, 12000, 10000));
}
```

Output:

```
1 item : Rp15000
3 items: Rp57000
5 items: Rp79000
```

> 📷 *(screenshot)*

---

### 2.5 PERCOBAAN 5 - Programs with Functions versus Without Functions


```java
import java.util.Scanner;

public class CuboidCalculator05 {
    static int calculateArea(int length, int width) {
        int area = length * width;
        return area;
    }

    static int calculateVolume(int height, int a, int b) {
        int volume = calculateArea(a, b) * height;
        return volume;
    }

    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        int length, width, height, area, volume;

        System.out.println("Enter the length");
        length = input.nextInt();

        System.out.println("Enter the width");
        width = input.nextInt();

        System.out.println("Enter the height");
        height = input.nextInt();

        area = calculateArea(length, width);
        System.out.println("The area of the rectangle is " + area);

        volume = calculateVolume(height, length, width);
        System.out.println("The volume of the cuboid is " + volume);
        input.close();
    }
}
```

**Validation (length 4, width 3, height 5):**

```
The area of the rectangle is 12
The volume of the cuboid is 60
```

> 📷 *(screenshot)*

#### Questions

**1. Is the output the same? Describe the execution order.**

Yes, both versions give the same output: area = `12` and volume = `60`.

Execution order (version with functions):
1. The program starts at `main`; the `Scanner` and variables are created.
2. The user enters `length = 4`, `width = 3`, `height = 5`.
3. `calculateArea(4, 3)` is called, computes `4 * 3 = 12`, returns `12` to `main`, and it is stored in `area`.
4. `main` prints `The area of the rectangle is 12`.
5. `calculateVolume(5, 4, 3)` is called (`height = 5, a = 4, b = 3`).
6. Inside `calculateVolume`, `calculateArea(4, 3)` is called first and returns `12`.
7. Back in `calculateVolume`: `12 * 5 = 60`, then `60` is returned to `main` and stored in `volume`.
8. `main` prints `The volume of the cuboid is 60`, closes the scanner, and the program ends.

**2. `FunctionTrace` output.**

```
8 6 4 2 
3 1 
```

Order of calls on lines 18-21:
- Line 18: `multiplyByTwo(3)` returns `6`, so `a = 6`.
- Line 19: the argument `multiplyByTwo(1)` is evaluated first and returns `2`, then `add(6, 2)` returns `8`, so `b = 8`.
- Line 20: `display(8)` prints `8 6 4 2 ` (i = 8, 6, 4, 2) and a new line.
- Line 21: the innermost expression is evaluated first: `add(8, -6)` = `2`, then `+ 1` = `3`, then `display(3)` prints `3 1 ` (i = 3, 1).

**3. Swapped arguments in `calculateVolume`.**

`calculateVolume(length, width, height)` = `calculateVolume(4, 3, 5)`, so `height = 4, a = 3, b = 5`, and the result is `calculateArea(3, 5) * 4 = 15 * 4 = 60`. The result is **not different** here because volume is a multiplication of three numbers, and multiplication is commutative. However, the parameter names become misleading (the value of `length` would be treated as `height`).

Example where the result **becomes wrong** if swapped:

```java
static int subtract(int a, int b) { return a - b; }
subtract(10, 3); // 7
subtract(3, 10); // -7
```

Another example is `calculateDiscount(int total, ...)` or `percentage(int part, int whole)`.

Can the compiler detect it? **Not** if the swapped arguments have the same data type (e.g. `int, int`), because the code is still valid; it becomes a *logic error*. In contrast, `Menu(true, "Andi")` is caught by the compiler because `boolean` and `String` are different types, so we get a compile-time error.

**4. `calculateCuboidSurfaceArea`.**

```java
static int calculateCuboidSurfaceArea(int length, int width, int height) {
    return 2 * (calculateArea(length, width)
              + calculateArea(length, height)
              + calculateArea(width, height));
}
```

Test with 3 cuboids:

| Cuboid (l x w x h) | Surface area | Volume |
|---|---|---|
| 4 x 3 x 5 | 94 | 60 |
| 2 x 2 x 2 | 24 | 8 |
| 6 x 4 x 3 | 108 | 72 |

Comparison: the **version with functions** is more concise because the formula is written once and called for each cuboid, whereas without functions the same formulas must be copied for every cuboid. It is also easier to fix: if a formula is wrong, we correct it in **one function** and all calls are fixed automatically; without functions, every copy must be found and edited, and it is easy to miss one.

> 📷 *(screenshot)*

---

## 3: TUGAS (ASSIGNMENT)

### Tugas 1 - Solid Geometry (Odd attendance number -> `CylinderCone05`)

**Source code:** [CylinderCone05.java](Jobsheet12/CylinderCone05.java)

```java
import java.util.Scanner;

public class CylinderCone05 {
    static double circleArea(double r) {
        return Math.PI * r * r;
    }

    static double cylinderVolume(double r, double h) {
        return circleArea(r) * h;
    }

    static double cylinderSurfaceArea(double r, double h) {
        return 2 * Math.PI * r * (r + h);
    }

    static double coneVolume(double r, double h) {
        return cylinderVolume(r, h) / 3;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int choice;

        do {
            System.out.println("\n===== CYLINDER & CONE CALCULATOR =====");
            System.out.println("1. Cylinder Volume");
            System.out.println("2. Cylinder Surface Area");
            System.out.println("3. Cone Volume");
            System.out.println("0. Exit");
            System.out.print("Choose: ");
            choice = sc.nextInt();

            if (choice >= 1 && choice <= 3) {
                System.out.print("Enter radius: ");
                double r = sc.nextDouble();
                System.out.print("Enter height: ");
                double h = sc.nextDouble();

                switch (choice) {
                    case 1:
                        System.out.printf("Cylinder volume = %.2f%n", cylinderVolume(r, h));
                        break;
                    case 2:
                        System.out.printf("Cylinder surface area = %.2f%n", cylinderSurfaceArea(r, h));
                        break;
                    case 3:
                        System.out.printf("Cone volume = %.2f%n", coneVolume(r, h));
                        break;
                }
            } else if (choice != 0) {
                System.out.println("Invalid choice");
            }
        } while (choice != 0);

        System.out.println("Program finished.");
        sc.close();
    }
}
```

Function calls: `cylinderVolume` calls `circleArea`, and `coneVolume` calls `cylinderVolume`.

**Test (r = 7, h = 10):** cylinder volume = `1539.38`, cylinder surface area = `747.70`, cone volume = `513.13`.

> 📷 *(screenshot)*

---

### Tugas 2 - Waste Bank (`WasteBank05`)

**Source code:** [WasteBank05.java](Jobsheet12/WasteBank05.java)

```java
import java.util.Scanner;

public class WasteBank05 {
    static Scanner sc = new Scanner(System.in);
    static final double PRICE_PER_KG = 3000;

    static double[] inputDeposits(int n) {
        double[] deposits = new double[n];
        for (int i = 0; i < n; i++) {
            System.out.print("Deposit weight of customer " + (i + 1) + " (kg): ");
            deposits[i] = sc.nextDouble();
        }
        return deposits;
    }

    static void displayDeposits(double[] deposits) {
        System.out.println("\n=== Deposit Data ===");
        for (int i = 0; i < deposits.length; i++) {
            System.out.printf("Customer %d: %.2f kg%n", i + 1, deposits[i]);
        }
    }

    static double totalDeposits(double[] deposits) {
        double total = 0;
        for (double d : deposits) {
            total += d;
        }
        return total;
    }

    static double calculateBalance(double weight, double pricePerKg) {
        return weight * pricePerKg;
    }

    static int topDepositor(double[] deposits) {
        int maxIndex = 0;
        for (int i = 1; i < deposits.length; i++) {
            if (deposits[i] > deposits[maxIndex]) {
                maxIndex = i;
            }
        }
        return maxIndex;
    }

    public static void main(String[] args) {
        System.out.print("Enter the number of customers: ");
        int n = sc.nextInt();

        double[] deposits = inputDeposits(n);
        displayDeposits(deposits);

        System.out.println("\n=== Balance of Each Customer (Rp3,000/kg) ===");
        for (int i = 0; i < deposits.length; i++) {
            double balance = calculateBalance(deposits[i], PRICE_PER_KG);
            System.out.printf("Customer %d: Rp%,.0f%n", i + 1, balance);
        }

        System.out.printf("%nTotal deposits: %.2f kg%n", totalDeposits(deposits));

        int top = topDepositor(deposits);
        System.out.printf("Top depositor: Customer %d (%.2f kg)%n", top + 1, deposits[top]);
        sc.close();
    }
}
```

**Test (n = 3; 12.5, 20, 8):** balance = Rp37,500 / Rp60,000 / Rp24,000; total = 40.50 kg; top depositor = Customer 2 (20.00 kg).

> 📷 *(screenshot)*

---

### Tugas 3a - Laundry Summary (`LaundrySummary05`)

**Source code:** [LaundrySummary05.java](Jobsheet12/LaundrySummary05.java)

```java
import java.util.Scanner;

public class LaundrySummary05 {
    static Scanner sc = new Scanner(System.in);

    static void inputData(int[][] data, String[] services, String[] days) {
        for (int i = 0; i < data.length; i++) {
            for (int j = 0; j < data[i].length; j++) {
                System.out.print("Weight (kg) " + services[i] + " - " + days[j] + ": ");
                data[i][j] = sc.nextInt();
            }
        }
    }

    static void displayTable(int[][] data, String[] services, int[] prices, String[] days) {
        System.out.printf("%-14s %-10s", "Service", "Price/kg");
        for (String day : days) {
            System.out.printf("%-8s", day);
        }
        System.out.println();

        for (int i = 0; i < data.length; i++) {
            System.out.printf("%-14s Rp%-8d", services[i], prices[i]);
            for (int j = 0; j < data[i].length; j++) {
                System.out.printf("%-8d", data[i][j]);
            }
            System.out.println();
        }
    }

    static int totalPerService(int[][] data, int serviceIndex) {
        int total = 0;
        for (int j = 0; j < data[serviceIndex].length; j++) {
            total += data[serviceIndex][j];
        }
        return total;
    }

    static void displayTopService(int[][] data, String[] services) {
        int topIndex = 0;
        for (int i = 1; i < data.length; i++) {
            if (totalPerService(data, i) > totalPerService(data, topIndex)) {
                topIndex = i;
            }
        }
        System.out.println("Highest service: " + services[topIndex]
                + " (" + totalPerService(data, topIndex) + " kg)");
    }

    static int busiestDay(int[][] data) {
        int busiest = 0;
        int maxTotal = -1;
        for (int j = 0; j < data[0].length; j++) {
            int dayTotal = 0;
            for (int i = 0; i < data.length; i++) {
                dayTotal += data[i][j];
            }
            if (dayTotal > maxTotal) {
                maxTotal = dayTotal;
                busiest = j;
            }
        }
        return busiest;
    }

    static void displayIncome(int[][] data, String[] services, int[] prices) {
        int grandTotal = 0;
        for (int i = 0; i < data.length; i++) {
            int income = totalPerService(data, i) * prices[i];
            System.out.printf("Income %-14s: Rp%,d%n", services[i], income);
            grandTotal += income;
        }
        System.out.printf("Total income (all services): Rp%,d%n", grandTotal);
    }

    public static void main(String[] args) {
        String[] services = {"Wash & Dry", "Wash & Iron", "Iron Only", "Express"};
        int[] prices = {6000, 8000, 5000, 12000};
        String[] days = {"Mon", "Tue", "Wed", "Thu", "Fri", "Sat"};
        int[][] data = new int[services.length][days.length];

        inputData(data, services, days);

        System.out.println("\n=== LAUNDRY DATA (kg) ===");
        displayTable(data, services, prices, days);

        System.out.println();
        for (int i = 0; i < services.length; i++) {
            System.out.println("Total " + services[i] + ": " + totalPerService(data, i) + " kg");
        }

        displayTopService(data, services);
        System.out.println("Busiest day: " + days[busiestDay(data)]);

        System.out.println();
        displayIncome(data, services, prices);
        sc.close();
    }
}
```

**Expected result with the data from the question:**

| Item | Result |
|---|---|
| Total per service | Wash & Dry = 100 kg, Wash & Iron = 140 kg, Iron Only = 48 kg, Express = 34 kg |
| Highest service | Wash & Iron (140 kg) |
| Busiest day | Sat (82 kg) |
| Income | Rp600,000 / Rp1,120,000 / Rp240,000 / Rp408,000 |
| Total income | Rp2,368,000 |

> 📷 *(screenshot)*

---

### Tugas 3b - Laundry Summary with Dynamic Size

**Source code:** [LaundrySummaryDynamic05.java](Jobsheet12/LaundrySummaryDynamic05.java)

All functions from 3a stay the same, because they already use `data.length` and `data[i].length` instead of fixed numbers (4 and 6). Only `main` changes:

```java
public static void main(String[] args) {
    System.out.print("Enter the number of services: ");
    int serviceCount = sc.nextInt();
    System.out.print("Enter the number of days: ");
    int dayCount = sc.nextInt();

    String[] services = new String[serviceCount];
    int[] prices = new int[serviceCount];
    String[] days = new String[dayCount];

    for (int i = 0; i < serviceCount; i++) {
        System.out.print("Name of service " + (i + 1) + ": ");
        sc.nextLine(); // clear the leftover newline
        services[i] = sc.nextLine();
        System.out.print("Price per kg of " + services[i] + ": ");
        prices[i] = sc.nextInt();
    }

    for (int j = 0; j < dayCount; j++) {
        days[j] = "Day " + (j + 1);
    }

    int[][] data = new int[serviceCount][dayCount];
    inputData(data, services, days);

    System.out.println("\n=== LAUNDRY DATA (kg) ===");
    displayTable(data, services, prices, days);

    System.out.println();
    for (int i = 0; i < serviceCount; i++) {
        System.out.println("Total " + services[i] + ": " + totalPerService(data, i) + " kg");
    }

    displayTopService(data, services);
    System.out.println("Busiest day: " + days[busiestDay(data)]);

    System.out.println();
    displayIncome(data, services, prices);
    sc.close();
}
```

Key changes: the arrays and the 2D array are created **after** the sizes are read from the user, the days are generated as `Day 1`, `Day 2`, ..., and all calculation functions loop based on array length.

> 📷 *(screenshot)*

---

## 4: KESIMPULAN

1. A function groups a set of statements so it can be reused, which makes the program shorter, more readable, and easier to maintain.
2. Parameters pass input into a function, return values pass the result back to the caller, and a `static` function can be called directly from `main`.
3. A varargs parameter (`Type...`) accepts any number of arguments (including none), is treated as an array, and must be the last (and only) varargs parameter.
4. Functions can call other functions (e.g. `calculateVolume` calls `calculateArea`), so complex calculations can be built from small, simple pieces.

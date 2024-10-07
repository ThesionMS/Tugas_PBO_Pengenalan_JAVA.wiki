# Daftar Isi

* Fungsi Lambda
  - Pengenalan Fungsi Lambda
  - Percabangan dalam Fungsi Lambda
* Built-In Function
  - String Function
  - Numeric Function

# 1. Fungsi Lambda

## 1.1 Pengenalan Fungsi Lambda

Fungsi *lambda* (*lambda function*) merupakan fungsi khusus yang dapat dipanggil tanpa nama. Maka dari itu, fungsi *lambda* juga disebut *anonymous function*. Syntax `lambda` digunakan untuk membuat fungsi *lambda* dengan format sebagai berikut:

***Python Version***
`````Python
lambda arguments : expression
`````

***Java Version***
`````Java
parameter -> expression
`````

## 1.2 Contoh Dari Fungsi Lambda

***Python Version***
`````Python
x = lambda a: a + 10

print(x(5))  # Output: 15
`````

***Java Version***
`````Python
import java.util.function.Function;

public class Main {
    public static void main(String[] args) {
        // Lambda Expression in Java
        Function<Integer, Integer> x = (a) -> a + 10;

        // Menggunakan lambda function
        System.out.println(x.apply(5));  // Output: 15
    }
}
`````
Antarmuka Function<T, R>: Ini adalah antarmuka fungsional generik bawaan di Java, di mana T adalah tipe input, dan R adalah tipe output. Dalam contoh ini, Integer digunakan sebagai tipe input dan output.


## 1.2 Contoh Lainnya Dari Fungsi Lambda

***Python Version***
`````python
x = lambda a, b : a * b

print(x(5, 6))
`````

***Java Version***
`````java
import java.util.function.BiFunction;

public class Main {
    public static void main(String[] args) {
        // Lambda Expression in Java with two arguments
        BiFunction<Integer, Integer, Integer> x = (a, b) -> a * b;

        // Menggunakan lambda function
        System.out.println(x.apply(5, 6));  // Output: 30
    }
}
`````
BiFunction<T, U, R>: BiFunction digunakan untuk fungsi yang menerima dua argumen (T dan U) dan mengembalikan hasil (R). Dalam contoh ini, ketiga tipe data adalah Integer.
# 2. Array

Selain `list`, Python juga memiliki struktur data serupa yaitu `array`. Struktur data ini dapat diakses dengan cara melakukan import modul NumPy:

`````Python
import numpy as np # import modul numpy dengan alias sebagai np
`````

Apabila modul NumPy tidak ada, install terlebih dahulu di Anaconda Prompt atau terminal dengan mengetikkan:

`````Python
conda install numpy
`````

Walaupun serupa, tentu saja terdapat perbedaan antara Array dan List, yaitu

1. `array` bersifat *homogen* (hanya dapat menyimpan elemen-elemen dengan tipe data yang sama). Sedangkan, `list` bersifat *heterogen* (dapat menyimpan elemen-elemen dengan tipe data yang berbeda).
2. Banyak elemen dalam array bersifat *statis* (tetap). Sedangkan, banyak elemen dalam  `list` bersifat dinamis (dapat diubah-ubah).
3. `array` jauh lebih cepat dan hemat memory daripada `list`. Hal ini dikarenakan modul `numpy` dibangun di atas bahasa C yangmana jauh lebih cepat daripada Python (nanti kita akan buktikan). Alasan lainnya adalah karena elemen-elemen `array` tersimpan dalam memory yang terletak bersebelahan dan bertipe data sama, sehingga lebih cepat dan mudah diakses.
4. `array` memiliki banyak sekali method/fungsi untuk komputasi numerik. Sedangkan, `list` tidak punya. Sebagai informasi, NumPy memiliki kepanjangan 'Numerical Python', yangmana memang secara khusus digunakan untuk memfasilitasi komputasi-komputasi numerik.

## 2.1 Array Pada Python dan Java

***Python Version***
`````python
cars = ["Ford", "Volvo", "BMW"]

arr = [1, 2, 3, 4, 5]
`````

***Java Version***
`````java
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};

int[] myNum = {10, 20, 30, 40};
`````

## 2.2 Cara Mengakses Array Pada Python dan Java

***Python Version***
`````python
cars = ["Ford", "Volvo", "BMW"]
x = cars[0]

print(x)
`````

***Java Version***
`````java
public class Main {
  public static void main(String[] args) {
    String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
    System.out.println(cars[0]);
  }
}
`````

## 2.3 Melihat Panjang Array Pada Python dan Java

***Python Version***
`````python
cars = ["Ford", "Volvo", "BMW"]

x = len(cars)

print(x)
`````

***Java Version***
`````java
public class Main {
  public static void main(String[] args) {
    String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
    System.out.println(cars.length);
  }
}
`````

# 2. Multi-Dimensional Arrays

***Python Version***
`````python
arr_2d = [
    [1, 2, 3],
    [4, 5, 6]
]

print(arr_2d)
`````

***Java Version***
`````java
public class Main {
  public static void main(String[] args) {
    int[][] myNumbers = { {1, 2, 3, 4}, {5, 6, 7} };
    System.out.println(myNumbers[1][2]);  
  }
}
`````
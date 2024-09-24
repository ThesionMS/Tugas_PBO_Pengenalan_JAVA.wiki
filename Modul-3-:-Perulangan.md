# Daftar Isi
* Definisi Perulangan 
* Statement For 
* Statement While
* Nested Loop 
* Break & Continue

# Statement For 

***Python***
```python
for i in range (1,10):
    print(i)
```

***Java***
```java
public class main {
    public static void main(String[] args) {
        for (int i = 1; i < 10; i++) {
            System.out.println(i);
        }
    }
}
```

pada code diatas akan menghasilkan output seperti berikut : 

![image](https://user-images.githubusercontent.com/87255839/199231427-6be4b49c-eea1-44f5-8ce9-b68dd1296be5.png)

### Contoh penggunaan for untuk list: 

***Python***
```python
data = ['Ayam', 'Angsa','Burung Puyuh', 'Kalkun', 'Bebek']

for i in data:
   print("Saya punya peliharaan", i)
```
***Java***
```java
public class main{
    public static void main(String[] args) {
        String[] data = {"Ayam", "Angsa", "Burung Puyuh", "Kalkun", "Bebek"};

        for (String i : data) {
            System.out.println("Saya punya peliharaan " + i);
        }
    }
}
```
pada code diatas akan menghasilkan output seperti berikut :

![image](https://user-images.githubusercontent.com/87255839/199233392-40bde553-37d9-46a4-99c4-f1458891de32.png)

# Statement While 

***Python***
```python
i = 1

while i <= 5:
  print(i)
  i += 1
```

***Java***
```java
public class main {
    public static void main(String[] args) {
        int i = 1;
        while (i <= 5) {
        System.out.println(i);
        i+=1; /*atau bisa i++ */
        }
    }
}
```
pada code diatas akan menghasilkan output seperti berikut :

![image](https://user-images.githubusercontent.com/87255839/199237837-80f732e5-2a85-4422-bc82-e1d3526de71f.png)


# Nested Loop

***Python***
```python
for baris in range(5):
  for kolom in range(6):
    print('o', end = ' ')
  else:
    print('')
```
***Java***
```java
public class main {
    public static void main(String[] args) {
        for (int baris = 0; baris < 5; baris++) {
            for (int kolom = 0; kolom < 6; kolom++) {
                System.out.print("o ");
            }
            System.out.println();
        }
    }
}
```

pada code diatas akan menghasilkan output seperti berikut :

![image](https://user-images.githubusercontent.com/87255839/199244010-b5daca8f-ccf6-4ada-abd9-de05bc3a3887.png)

# Break & Continue

## Statement Break 

***Python***
```python
print("Contoh break:")
for i in range(1, 6):
    if i == 3:
        break  # Keluar dari loop ketika i = 3
    print("i =", i)
```

***Java***
```java
public class main {
    public static void main(String[] args) {
        System.out.println("Contoh break:");
        for (int i = 1; i <= 5; i++) {
            if (i == 3) {
                break;  // Keluar dari loop ketika i = 3
            }
            System.out.println("i = " + i);
       }
    }
}
```
pada code diatas akan menghasilkan output seperti berikut :

![image](https://user-images.githubusercontent.com/87255839/199245529-5da62c4d-eeb1-4f29-9312-b3c28378da69.png)

## Statement Continue

***Python***
```python
for i in range(1, 6):
    if i == 3:
        continue  # Lewati iterasi ketika i = 3
    print("i =", i)
```

***Java***
```java
public class main {
    public static void main(String[] args) {
        System.out.println("\nContoh continue:");
        for (int i = 1; i <= 5; i++) {
            if (i == 3) {
                continue;  // Lewati iterasi ketika i = 3
            }
            System.out.println("i = " + i);
        }
    }
}
```
pada code diatas akan menghasilkan output seperti berikut :

![image](https://user-images.githubusercontent.com/87255839/199246809-2ac9393c-6df6-466e-9eef-343d5f466ad5.png)















## 1. Pengantar Binary Search Tree (BST)

<img width="2100" height="1500" alt="mceu_84439392511669871740092" src="https://github.com/user-attachments/assets/fef6b9d8-628a-4dbd-860b-3e24d644720e" />

**Binary Search Tree** adalah struktur data pohon biner (binary tree) yang memenuhi sifat berikut:

- Setiap node memiliki paling banyak **dua anak**: anak kiri dan anak kanan.
- Untuk setiap node dengan nilai `x`:
  - Semua nilai di **subtree kiri** ≤ `x`
  - Semua nilai di **subtree kanan** > `x`
- Tidak ada duplikasi nilai (dalam implementasi standar).

Sifat ini memungkinkan operasi **search**, **insert**, dan **delete** dilakukan dengan kompleksitas rata-rata **O(log n)** jika pohon tetap seimbang.

## 2. Representasi Node

```python
class Node:
    def __init__(self, value):
        self.value = value
        self.left = None
        self.right = None
```

## 3. Fungsi-Fungsi Primitive (Wajib Diimplementasikan Secara Rekursif)

Berikut adalah fungsi-fungsi dasar beserta penjelasan tujuan dan template kode yang **wajib diisi** oleh peserta didik.

### 3.1 `createTree(value)`
Membuat pohon baru dengan node root bernilai `value`.

```python
def createTree(value):
    return Node(value)
```

### 3.2 `addNode(root, value)`
Menambahkan node baru dengan nilai `value` ke dalam BST secara rekursif sambil menjaga sifat BST.

```python
def addNode(root, value):
    if root is None:
        return Node(value)
    
    if value < root.value:
        root.left = addNode(root.left, value)
    elif value > root.value:
        root.right = addNode(root.right, value)
    # jika value == root.value → tidak ditambahkan (no duplicates)
    
    return root
```

### 3.3 `displayInorder(root)`
Menampilkan seluruh isi pohon menggunakan **inorder traversal** (kiri → akar → kanan).  
Hasilnya akan terurut secara ascending.

```python
def displayInorder(root):
    if root is not None:
        displayInorder(root.left)
        print(root.value, end=" ")
        displayInorder(root.right)
```

### 3.4 `searchNode(root, value)`
Mencari apakah suatu nilai ada di dalam BST. Mengembalikan `True` jika ditemukan, `False` jika tidak.

```python
def searchNode(root, value):
    if root is None:
        return False
    if root.value == value:
        return True
    if value < root.value:
        return searchNode(root.left, value)
    return searchNode(root.right, value)
```

### 3.5 `countNodes(root)`
Menghitung jumlah total node dalam BST.

```python
def countNodes(root):
    if root is None:
        return 0
    return 1 + countNodes(root.left) + countNodes(root.right)
```

### 3.6 `getMinValue(root)`
Mengembalikan nilai terkecil dalam BST (selalu berada di node paling kiri).

```python
def getMinValue(root):
    if root is None:
        return None
    if root.left is None:
        return root.value
    return getMinValue(root.left)
```

### 3.7 `getMaxValue(root)`
Mengembalikan nilai terbesar dalam BST (selalu berada di node paling kanan).

```python
def getMaxValue(root):
    if root is None:
        return None
    if root.right is None:
        return root.value
    return getMaxValue(root.right)
```

## 4. Contoh Penggunaan Lengkap (Main Program)

Berikut contoh penggunaan semua fungsi di atas dengan data yang **berbeda** dari soal latihan utama (agar siswa tidak menyalin langsung).

```python
# === Contoh Main Program ===
if __name__ == "__main__":
    # 1. Buat tree dengan root = 100
    root = createTree(100)
    
    # 2. Tambahkan beberapa nilai
    values_to_add = [60, 150, 40, 80, 120, 180, 70]
    for val in values_to_add:
        addNode(root, val)
    
    # 3. Tampilkan inorder traversal
    print("Inorder Traversal:", end=" ")
    displayInorder(root)
    print()   # baris baru
    
    # 4. Informasi tambahan
    print(f"Jumlah Node      : {countNodes(root)}")
    print(f"Nilai Terkecil   : {getMinValue(root)}")
    print(f"Nilai Terbesar   : {getMaxValue(root)}")
    
    # 5. Contoh pencarian
    test_values = [80, 99, 180]
    for v in test_values:
        found = searchNode(root, v)
        print(f"Search {v}: {'Ditemukan' if found else 'Tidak ditemukan'}")
```

**Output contoh yang diharapkan:**

```
Inorder Traversal: 40 60 70 80 100 120 150 180 
Jumlah Node      : 8
Nilai Terkecil   : 40
Nilai Terbesar   : 180
Search 80: Ditemukan
Search 99: Tidak ditemukan
Search 180: Ditemukan
```

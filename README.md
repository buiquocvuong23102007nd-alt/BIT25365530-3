# BIT25365530-3
# ===== BÀI 1 =====
def bai1():
    so = int(input("Nhập số: "))
    if so >= 0:
        if so % 2 == 0:
            print("Số chẵn")
        else:
            print("Số lẻ")
    else:
        print("Phải nhập số >= 0")


# ===== BÀI 2 =====
def bai2():
    chuoi = input("Nhập chuỗi: ")
    print("Độ dài:", len(chuoi))
    print("In hoa:", chuoi.upper())


# ===== BÀI 3 =====
def bai3():
    tong = 0
    print("Các số lẻ:")
    for i in range(1, 31, 2):
        print(i)
        tong += i
    print("Tổng =", tong)


# ===== BÀI 4 =====
def tinh_tong(n):
    if n <= 1:
        return n
    return n + tinh_tong(n - 1)

def bai4():
    n = int(input("Nhập n: "))
    print("Tổng =", tinh_tong(n))


# ===== BÀI 5 =====
class Flower:
    def __init__(self, color):
        self.__color = color

    def get_color(self):
        return self.__color

    def set_color(self, color):
        self.__color = color

def bai5():
    flower = Flower("Red")
    print(flower.get_color())
    flower.set_color("Blue")
    print(flower.get_color())


# ===== BÀI 6 =====
def selection_sort(arr):
    for i in range(len(arr)):
        min_idx = i
        for j in range(i + 1, len(arr)):
            if arr[j] < arr[min_idx]:
                min_idx = j
        if min_idx != i:
            arr[i], arr[min_idx] = arr[min_idx], arr[i]
    return arr

def bai6():
    arr = list(map(int, input("Nhập mảng (cách nhau bằng dấu cách): ").split()))
    print("Mảng sau khi sắp xếp:", selection_sort(arr))


# ===== MENU =====
while True:
    print("\n--- MENU ---")
    print("1. Kiểm tra chẵn lẻ")
    print("2. Xử lý chuỗi")
    print("3. Tổng số lẻ 1-30")
    print("4. Đệ quy tính tổng")
    print("5. Class Flower")
    print("6. Selection Sort")
    print("0. Thoát")

    chon = input("Chọn bài: ")

    if chon == "1":
        bai1()
    elif chon == "2":
        bai2()
    elif chon == "3":
        bai3()
    elif chon == "4":
        bai4()
    elif chon == "5":
        bai5()
    elif chon == "6":
        bai6()
    elif chon == "0":
        break
    else:
        print("Chọn sai!")

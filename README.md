# Özyinelemeli Fibonacci Fonksiyonu

## Fibonacci Dizisi Nedir?

Fibonacci dizisi, her sayının kendisinden önce gelen iki sayının toplamıyla elde edildiği bir sayı dizisidir. Dizi 0 ve 1 ile başlar.

Fibonacci dizisi:

0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89...

Fibonacci dizisi matematik, algoritma ve bilgisayar bilimleri gibi birçok alanda kullanılmaktadır.

## Özyineleme (Recursive) Nedir?

Özyineleme, bir fonksiyonun kendi kendisini çağırmasıdır. Fonksiyon, belirlenen durma koşuluna ulaşıncaya kadar çalışmaya devam eder.

## Python Kodu

```python
def fibonacci(n):
    if n == 0:
        return 0
    elif n == 1:
        return 1
    else:
        return fibonacci(n-1) + fibonacci(n-2)

print(fibonacci(10))
```

## Kodun Çalışma Mantığı

- Girilen değer 0 ise fonksiyon 0 döndürür.
- Girilen değer 1 ise fonksiyon 1 döndürür.
- Diğer durumlarda fonksiyon kendisini çağırarak önceki iki Fibonacci değerini toplar.

## Programın Çıktısı

F(10) = 55

## Sonuç

Python programlama dili kullanılarak özyinelemeli Fibonacci fonksiyonu oluşturulmuştur. Fonksiyon içerisinde herhangi bir döngü kullanılmadan 10 değeri için 55 sonucu elde edilmiştir. Program Python IDLE ortamında başarıyla çalıştırılmıştır.

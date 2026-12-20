# C++'ta Dinamik Bellek Yönetimi

## Nerede karşılaştım?

Programlamaya Giriş dersinde kendi String sınıfımı oluşturma ödevi üzerinde çalışırken dinamik bellek yönetimi konusuyla karşılaştım.

## Ne öğrendim?

C++ programlama dilinde new operatörünün programın çalışma zamanında bellek ayırmak, delete operatörünün ise ayrılan belleği serbest bırakmak için kullanıldığını öğrendim. Dinamik olarak oluşturulan dizilerde ise belleğin new[] ile ayrıldığını ve delete[] ile serbest bırakıldığını öğrendim.

## Örnek
```
#include <iostream>
using namespace std;

int main() {
    int* sayi = new int(25);

    cout << *sayi << endl;

    delete sayi;

    return 0;
}
```

## Kaynak
[Microsoft Learn - new ve delete operatörleri](https://learn.microsoft.com/tr-tr/cpp/cpp/new-and-delete-operators?view=msvc-170)

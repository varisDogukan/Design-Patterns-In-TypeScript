# Factory nedir (tek cümle)

**Nesne oluşturma işini, onu kullanan yerden ayıran** bir katmandır. Müşteri kodu “hangi sınıf?” bilmez; **arayüzü** bilir, “hangi somut sınıf”ı üretileceğine **fabrika** karar verir (çoğu zaman çalışma anında).

## Ne zaman kullanılır?

-   **Hangi sınıfın üretileceği runtime’da belli** oluyorsa (kullanıcı seçimi, konfig, çevresel koşul).
-   “`if/else` ile `new SmallChair() / new BigChair()`” gibi **çoğalan koşulları tek noktada toplamak** istiyorsan.
-   **Müşteri kodunu somut sınıflardan koparmak** (loose coupling), sadece **arayüz** ile çalıştırmak istiyorsan.
-   **Test edilebilirlik** (mock üretmek kolaylaşır) ve **genişletilebilirlik** (yeni tip eklemek) istiyorsan.
-   Bir **framework/SDK** yazıp **oluşturma ayrıntılarını gizlemek** istiyorsan.

## Varyantlar (karıştırılanlar)

-   **Simple Factory**: Statik bir `create(type)`—tüm seçim mantığı burada. _(Senin sandalyeli örnek)_
-   **Factory Method**: Üst sınıf “oluşturma adımını” soyutlar; **alt sınıflar** farklı ürünler üretir. “Delegation to subclass” vurgusu buraya ait.
-   **Abstract Factory**: **Ürün aileleri** üretir (örn. MacUIFactory → MacButton/MacCheckbox).

## Artılar

-   Kullanım ile oluşturma **ayrılır**, bağımlılık **azalır**.
-   **Açık/kapalı** ilkesine uygun: yeni tip eklemek kolay.
-   **Tek sorumluluk**: oluşturma mantığı tek yerde.

## Eksiler

-   Ek bir katman/sınıf sayısı → **karmaşıklık**. (YAGNI: ihtiyacın yoksa ekleme.)
-   Yanlış kullanılırsa “her şeye fabrika” aşırılığı.

## TypeScript ipuçları

-   Dönüşü **arayüz** olarak tanımla:

    ```ts
    interface IChair {
        getDimensions(): { height: number; width: number; depth: number }
    }
    ```

-   Girdi anahtarlarını **union literal** ile tip güvenli yap:

    ```ts
    type ChairType = 'small' | 'medium' | 'big'
    ```

-   `switch` yerine **kayıt/harita** kullanmak bakımı kolaylaştırır:

    ```ts
    const registry: Record<ChairType, () => IChair> = {
        small: () => new SmallChair(),
        medium: () => new MediumChair(),
        big: () => new BigChair(),
    }
    const chair = registry[type]()
    ```

-   Müşteri kodu **somut sınıfları bilmez**:

    ```ts
    const c: IChair = ChairFactory.create('big')
    ```

## 10 sn’lik karar ağacı

-   Sadece tek tip nesne mi? → **Normal `new`**.
-   Birkaç alternatif ve koşulla seçim mi? → **Simple Factory**.
-   Aile/aile kombinasyonları mı? → **Abstract Factory**.
-   Üretme adımı alt sınıflara bırakılmalı mı? → **Factory Method**.

Özetle: Factory, **oluşturmayı soyutlayıp** müşteri kodunu sadeleştirir ve tip güvenliği + genişletilebilirlik kazandırır; ihtiyaç varsa kullan, yoksa gereksiz karmaşıklık olur.

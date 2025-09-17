# Özet (ne & neden?)

-   **Problem:** Nesneleri doğrudan `new` ile her yerde oluşturmaya başlarsan, “hangi sınıfı seçeyim, kurulum ayrıntıları ne?” gibi **oluşturma (creation) karmaşası** iş mantığının içine sızar.
-   **Çözüm (Factory):** Nesne oluşturmayı **ayrı bir katmana** (fabrika) taşı. Çağıran kod sadece “tür/konfig” söyler; **hangi sınıfın** nasıl `new`leneceğini **factory bilir**.
-   **Kazanımlar:**

    -   Çalışma zamanında **dinamik seçim** (hangi sınıf?)
    -   Oluşturma ayrıntıları **saklanır** (client sade kalır)
    -   Kod **okunur/test edilebilir** olur; dokümantasyonu kolaylaşır.

# Slayttaki metnin Türkçeleştirilmiş özeti

-   Normalde sınıfların içinde/metodlarda doğrudan `new` yaparız; bu kabul edilebilir ama bazen **kullanım yeri ile oluşturma** arasına bir soyutlama eklemek istersin → **Factory**.
-   Bu ek soyutlama sayesinde **hangi sınıfın oluşturulacağı** koşula göre **runtime’da** seçilebilir.
-   Öncesinde: client doğrudan `new ConcreteClass()` yapıyordu. Sonrasında: client **Factory**’yi çağırır, factory dışarıda doğru “concrete product”ı üretir.
-   Örnek: Ev tasarım uygulaması varsayılan “chair” ekliyordu. Factory ekleyince kullanıcı, **çalışma zamanında** sandalye tipini ve adedini seçebilir. “Kod başlarken sabit” olan şey **seçilebilir** hale gelir.
-   Oluşturma karmaşası client’tan **gizlenir**; kod **daha okunur** ve **genişletilebilir** olur.
    (Not: Yeni ürün eklemek çoğu basit factory’de fabrikayı da güncellemeyi gerektirir; bu OCP açısından bir trade-off’tur.)

# Terminoloji (slayttaki listeye göre)

-   **Product Interface (`IProduct`)**: Ürünlerin ortak yüzeyi (metot/alan sözleşmesi).
-   **Concrete Product**: Bu arayüzü uygulayan gerçek sınıflar (A, B, C).
-   **Creator (Factory Class/Method)**: “İstediğim ürün şu” denince **doğru Concrete Product**’ı döndüren yer.
-   **Concrete Creator (slaytta client olarak kullanılmış)**: Fabrikayı çağıran uygulama/servis/komponent.

    > Klasik GoF’ta “ConcreteCreator” genelde Factory-Method’un alt sınıfıdır; slayt bunu “client” anlamında kullanmış — kavramsal farkı bilmek iyi.

# UML diyagramını nasıl okumalı?

-   Solda **FactoryClass**: `createObject(): IProduct` metoduyla, bir **“type”** alanına/param’ına göre ürün döndürüyor.
-   Sağda **IProduct** ve onu uygulayan **ConcreteProductA/B/C** (ve muhtemelen ortak bazı davranışları toplayan bir `ConcreteProduct` tabanı).
-   **Client → Factory** → `IProduct` döner; client **A mı B mi** bilmez, sadece arayüzü kullanır.

# TypeScript ile minimal, “idiomatic” örnek

```ts
// 1) Ürün arayüzü
interface Chair {
    render(): string
}

// 2) Concrete products
class ModernChair implements Chair {
    render() {
        return 'Modern chair'
    }
}
class ClassicChair implements Chair {
    render() {
        return 'Classic chair'
    }
}

// 3) Seçim anahtarı (union → derleyici güvencesi)
type ChairKind = 'modern' | 'classic'

// 4A) Fonksiyonel (tercih edilen) basit factory
const creators: Record<ChairKind, () => Chair> = {
    modern: () => new ModernChair(),
    classic: () => new ClassicChair(),
}
function createChair(kind: ChairKind): Chair {
    return creators[kind]()
}

// 4B) İstersen sınıf tabanlı
class ChairFactory {
    static create(kind: ChairKind): Chair {
        switch (kind) {
            case 'modern':
                return new ModernChair()
            case 'classic':
                return new ClassicChair()
            default: {
                const _exhaustive: never = kind
                return _exhaustive
            }
        }
    }
}

// 5) Client
const chair = createChair('modern')
console.log(chair.render()) // "Modern chair"
```

**Notlar (TS avantajları):**

-   `ChairKind` bir **union** olduğu için yanlış tür seçimi derleme zamanında yakalanır.
-   `Record<Kind, ...>` ile **tür-güvenli harita** kurduk; yeni ürün ekleyince derleyici seni creators’a ekleme yapman için zorlar.
-   Çoğu projede “**fonksiyonel factory**” (4A) sınıf tabanlı olana göre daha **basit/test edilebilir** olur.

# Ne zaman kullanılır? (pratik sinyaller)

-   Nesne oluşturma **karmaşık** (çok parametre/ön koşul/bağımlılık) veya **değişken** (türe göre farklı kurulum) olduğunda.
-   **Çalışma zamanında seçim** (config, feature flag, kullanıcı tercihi).
-   Oluşturma ayrıntılarını **saklamak** istiyorsun (DI/Adapter/Proxy ile iyi anlaşır).

# Artılar – Eksiler

-   ✅ Client sade, test edilebilir; oluşturma tek yerde toplanır.
-   ✅ Tür güvenliği (union/Record) + kolay genişletilebilirlik.
-   ⚠️ **Basit Factory**’de yeni ürün eklemek fabrikayı da değiştirtir (OCP trade-off).
-   ⚠️ Gereksiz kullanılırsa soyutlama şişer; doğrudan `new` bazen daha net.

# Kardeş kalıplarla farkı (çok önemli)

-   **Simple Factory (bu slaytın özü):** Tek bir fonksiyon/sınıf uygun concrete’i seçer. GoF’ta resmi kalıp değil, ama pratikte en çok kullanılan.
-   **Factory Method:** Bir **üst sınıf (Creator)** “factory method” bildirir, **alt sınıflar** hangi concrete’in üretileceğine karar verir.
-   **Abstract Factory:** **İlgili ürün ailelerini** (ör. `Button` + `Checkbox`) birlikte üretmek için bir arayüz sunar; her “aile” için ayrı fabrika implementasyonu vardır.

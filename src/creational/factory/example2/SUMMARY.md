Example2 diyagram, **Factory (basit factory / factory method)** fikrini TypeScript’e nasıl uygularız onu anlatıyor. Kısaca özetleyeyim, sonra temiz bir TS kodu vereyim.

# Diyagramın anlattığı şey (Türkçe)

-   **IChair**: Tüm sandalyelerin ortak sözleşmesi (örn. `getDimensions()`).
-   **Chair**: Ortak alan/uygulama veren **üst sınıf** (yükseklik, genişlik, derinlik tutar).
-   **SmallChair / MediumChair / BigChair**: `Chair`’dan türeyen **somut** sınıflar.
-   **ChairFactory**: Dış dünyadan bir “tip” alır (örn. `"small" | "medium" | "big"`) ve **uygun sınıfı üretip** `IChair` olarak döner.
-   **Client**: Somut sınıf adlarını **bilmez**, yalnızca fabrikayı ve arayüzü kullanır.

> Amaç: **oluşturma (new)** ile **kullanımı** birbirinden ayırmak. Böylece müşteri kodu somut sınıflara bağımlı kalmaz.

# TypeScript kodu (güvenli ve sade)

```ts
type Dimensions = { height: number; width: number; depth: number }

interface IChair {
    getDimensions(): Dimensions
}

abstract class Chair implements IChair {
    constructor(
        protected readonly height: number,
        protected readonly width: number,
        protected readonly depth: number
    ) {}
    getDimensions(): Dimensions {
        return { height: this.height, width: this.width, depth: this.depth }
    }
}

class SmallChair extends Chair {
    constructor() {
        super(40, 40, 40)
    }
}
class MediumChair extends Chair {
    constructor() {
        super(60, 60, 60)
    }
}
class BigChair extends Chair {
    constructor() {
        super(80, 80, 80)
    }
}

type ChairType = 'small' | 'medium' | 'big'

class ChairFactory {
    // switch’li basit sürüm
    static create(type: ChairType): IChair {
        switch (type) {
            case 'small':
                return new SmallChair()
            case 'medium':
                return new MediumChair()
            case 'big':
                return new BigChair()
        }
    }

    // Alternatif: kayıt/harita (switch büyürse daha bakımlı)
    static fromMap(type: ChairType): IChair {
        const registry: Record<ChairType, () => IChair> = {
            small: () => new SmallChair(),
            medium: () => new MediumChair(),
            big: () => new BigChair(),
        }
        return registry[type]()
    }
}

// Client code – somut sınıfları bilmeden kullanır
const c1 = ChairFactory.create('small')
const c2 = ChairFactory.create('big')

console.log(c1.getDimensions()) // { height: 40, width: 40, depth: 40 }
console.log(c2.getDimensions()) // { height: 80, width: 80, depth: 80 }
```

# Neden iyi?

-   **Gevşek bağlılık:** Client yalnızca `IChair` ve fabrikayı bilir.
-   **Oluşturma mantığı tek yerde:** Boyut seçimi, cache etme, konfigürasyona göre sınıf seçme vs. hep factory’de toplanır.
-   **Test edilebilirlik:** Mock/Stub üretmek kolaylaşır (fabrikayı veya arayüzü sahteleyebilirsin).

# Dikkat / varyantlar

-   Çok tip olunca `switch` kabarır → **registry** (map) veya **Factory Method** (alt sınıflar kendi yaratır) veya **Abstract Factory** (ürün aileleri) daha iyi olur.
-   Arayüz yeterliyse `Chair`’ı abstract yapmak şart değil; doğrudan sınıflar `IChair`’ı `implements` edebilir.
-   `ChairType` için string yerine **`enum`** ya da **union literal** (yukarıdaki gibi) kullanmak tip güvenli.

Bu kadar! Diyagramdaki oklar:

-   **Boş üçgen**: kalıtım/uygulama (extends/implements),
-   **Düz çizgi** fabrikaya giden ilişki: “client, factory’yi **kullanır**”,
-   **Factory → Concrete**: factory, uygun somut sınıfı **oluşturur**.

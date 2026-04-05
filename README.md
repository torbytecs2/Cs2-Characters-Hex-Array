# CS2 Characters Hex Array 🎮

Counter-Strike 2 karakter modelleri için optimize edilmiş, C++ projelerinde doğrudan kullanılabilir Hex Array (Header) koleksiyonu. 

## ✨ Özellikler
- **Kapsamlı Arşiv:** Oyundaki ana karakterlerin (Phoenix, SAS, FBI, SWAT vb.) model verilerini içerir.
- **Kullanıma Hazır:** `.h` formatındaki dosyaları doğrudan `#include` ederek projelerinize dahil edebilirsiniz.
- **Hafif ve Hızlı:** Bellek dostu yapısıyla harici (external) veya dahili (internal) araçlar için uygundur.

## 📁 İçerik Listesi
Proje içerisinde aşağıdaki karakterlerin verileri bulunmaktadır:
- `ctm_sas.h` (SAS birimi)
- `ctm_fbi.h` (FBI birimi)
- `tm_phoenix.h` (Phoenix ekibi)
- `tm_leet_varianta.h` (L33T Crew)
- *Ve diğer tüm varyantlar...*

## 🚀 Kullanım
Header dosyalarını projenizin dizinine ekledikten sonra şu şekilde çağırabilirsiniz:

```cpp
#include "ctm_sas.h"

// Örnek kullanım:
// char* modelData = const_cast<char*>(sas_hex_array);

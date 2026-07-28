## 📊 Veri Analizi ve Sayısal Sorgular
Bu bölümde, `dvdrental` veritabanı üzerinde verilerin analizi ve belirli kriterlere göre sayılması üzerine odaklanılmıştır.

### Yapılan Çalışmalar
*   **Benzersiz Değer Tespiti:** `DISTINCT` kullanarak `replacement_cost` sütunundaki tekrarsız değerlerin listelenmesi.
*   **Sayısal Analiz:** `COUNT(DISTINCT ...)` ile farklı kiralama maliyeti çeşitliliğinin hesaplanması.
*   **Koşullu Saydırma:** `WHERE` ve `LIKE` operatörleri ile birleştirilmiş; örneğin 'T' ile başlayan ve 'G' derecelendirmesine sahip filmlerin sayısının bulunması.
*   **Karakter Uzunluğu ve Filtreleme:** Belirli uzunluktaki (5 karakter) ülke isimlerinin ve belirli bir karakterle ('R'/'r') biten şehirlerin filtrelenerek sayılması.

### Kullanılan SQL Komutları
*   **`COUNT()`**: Belirli bir koşulu sağlayan satır sayısını verir.
*   **`DISTINCT`**: Veri setindeki tekrarlayan kayıtları eler, benzersiz olanları bırakır.
*   **`ILIKE`**: Büyük/küçük harf ayrımı yapmaksızın metin arama yapar.
*   **`_` (Alt Çizgi)**: `LIKE` içerisinde karakter uzunluğunu belirlemek için kullanılır.

---
*Bu kısım, veritabanı üzerindeki istatistiksel sorgulama yeteneklerini geliştirmek amacıyla hazırlanmıştır.*

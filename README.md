# 🚀 Pokemon Go Card Game

- Bu proje, React kullanarak geliştirilmiş bir kart oyunu simülasyonudur. Uygulama, rastgele seçilen Pokemon kartlarını iki oyuncu arasında paylaştırır ve toplam deneyim puanlarına (Experience) göre kazananı belirler.

# 🎮 Proje Hakkında

- Uygulama başladığında, mevcut Pokemon listesinden (Charmander, Gengar, Mewtwo vb.) rastgele iki el oluşturulur. Her elin toplam gücü hesaplanır ve arayüzde "Winning Player" veya "Losing Player" olarak görselleştirilir.

# 🛠 Kullanılan Teknolojiler

- React.js: Bileşen tabanlı mimari (Class Components).

- CSS3: Özel kart tasarımları, gradyanlar ve gölgelendirmeler (Glassmorphism & Card UI).

- PokeAPI: Pokemon görsellerini çekmek için dış kaynaklı varlıklar.

# 💡 Teknik Yöntemler ve Mantık

- Data Flow: Veriler Pokegame -> Pokedex -> Pokecard hiyerarşisiyle "props" üzerinden aktarılır.

- Shuffle Logic: splice() ve Math.random() kullanılarak kartların her yenilemede rastgele dağıtılması sağlanmıştır.

- Conditional Rendering: Kazanan ve kaybeden taraflar, dinamik CSS sınıfları ve koşullu ifadelerle (Ternary operators) belirtilir.

- Default Props: Bileşenlerin sürdürülebilirliği için varsayılan veri setleri tanımlanmıştır.

# Ekran Görüntüsü

![](./public/screen.jpg)

# GIFs

![](./public/pokedox.gif)

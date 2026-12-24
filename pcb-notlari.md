# PCB notları

## Bağlantılar

İsimler Proteus çizimindeki gibidir (C1 = 10 nF, C2 = 10 µF; ödev şemasında tersi).

| Hat | Bağlı uçlar |
|---|---|
| + besleme | Klemens +, 555 pin 8 ve 4, 3RES (1K), 2RES (1,5K) |
| Pin 7 | 2RES ile 1RES (1,5K) arası |
| Pot üst ucu | 1RES'in diğer ucu, potun orta ucu |
| Pin 2 ve 6 | Birbirine, potun alt ucu, C2 + |
| Pin 3 | D1 katodu, 4RES (1K) |
| D1 anodu | 3RES |
| D2 anodu | 4RES |
| Pin 5 | C1 |
| GND | Klemens -, pin 1, C1, C2 -, D2 katodu |

## Delik ve pad ölçüleri (mm)

| Parça | Delik arası | Delik | Pad |
|---|---|---|---|
| Direnç | 10 | 0,8-1 | 2,54-3 |
| 555 / soket | 2,54 (sıralar arası 7,62) | 0,8 | 1,8 |
| 10 µF kondansatör | 2,54 | 0,8 | 2 |
| 10 nF kondansatör | 2,54 | 0,8 | 2 |
| LED | 2,54 | 0,8-1 | 1,8-2 |
| Potansiyometre | 5 | 1,3 | 3-3,5 |
| Klemens | 3,5 | 1,2 | 2,5 |

Çoğu tipik değerdir. Klemens ölçüleri aynı tipteki başka markalardan (Phoenix Contact 1843606, Degson) alındı, alınacak ürünün datasheet'i bulunamadı.

## Hız (hesap)

Pot sıfırdayken yaklaşık 32 Hz (sürekli yanıyor gibi görünür), sondayken yaklaşık 0,3 Hz.

## Basmadan önce

- [ ] Pot değeri 220k (çizimde 1k görünüyordu)
- [ ] Dirençlere simülasyon modeli ver: özel direnç parçasında `PRIMITIVE=NULL` var
- [ ] 11 parçanın hepsi kartta: 4 direnç, 2 kondansatör, 2 LED, pot, 555, klemens
- [ ] İsim ve numara Bottom Copper katmanında, üstten bakınca ters görünüyor
- [ ] Klemensin yanında + ve - yazıyor
- [ ] 1:1 kâğıt çıktı alındı, gerçek parçalar deliklere denendi

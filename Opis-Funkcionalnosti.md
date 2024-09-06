# Login i Register
Odradjeni su login i register korisnika, register ima odgovarajuće provere podataka prilikom unosa. Urađena je autorizacija pomoću JWT rokena, prilikom logina dobija se JWT token koji se dalje koristi radi pristupa zaštićenim delovima aplikacije.
Kredencijali:
Email:administrator@gmail.com
Pass:Administrator123
# CRUD operacije
Odradjeno kreiranje, čitanje, kreiranje, ažuriranje, brisanje za sve tabele u bazi.
# Pretraga podataka
Moguce je pretražiti podatke u svakoj tabeli pomoću keyword-a, svaka tabela ima svoju kolonu po kojoj se pretražuje, primer Username za tabelu User.
# Paginacija
Svaka pretraga bilo koje tabele ima paginaciju tabela?page=1.. broj item-a po strani se takodje može menjati
# Baza podataka
Baza je kreirana pristupom "code first": Ovaj pristup omogućava brzu i efikasnu izradu baze podataka direktno iz koda aplikacije.
# UseCase Log i Error Log
Prate se sva dešavanja u aplikaciji i upisuju u bazu, moguće ih je pretražiti sa više kriterijuma i paginacijom. Takodje se prati i svaka greška vreme kada se dogodila tako da možemo lako videti i rešiti je.
# Granulacija prava 
Detaljno definisanje prava i mogućnosti svakog korisnika.
# Validacija podataka
Za svaku tabelu je uradjena validacija podataka, da ne bi došlo do nekih problema prilikom kreiranja ili ažuriranja podataka, takođe da bi podaci bili u formatu u kakvom mi želimo da budu.
# Upload slike
Za svaki model je moguce izvrsiti upload slike.
# Slanje Email poruke
Moguće je slati email poruku kome mi želimo, u vidu json-a popunjavamo podatke koje želimo poslati.
# Arhitektura
Svi Use Case-ovi su podeljeni po folderima, svaka tabela je poseban folder tako da je veoma jasno i čitljivo gde se šta nalazi i lako za snalaženje.
# Svi Use Case-ovi
![Screenshot 2024-09-06 161630](https://github.com/user-attachments/assets/874af53f-63be-4740-a367-7e3d1844bd8a)

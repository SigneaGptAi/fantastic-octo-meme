# BlackEye OS V1.0

Aplicație web instalabilă (PWA) pentru camera telefonului/webcam.

## Funcții funcționale
- Live view prin permisiunea browserului
- Moduri Day, Classic Green, White Phosphor, Color Low Light, Space Contrast și Monocrom
- Zoom digital software 1x–8x, luminozitate, contrast și saturație
- Fotografii JPEG și înregistrări WebM descărcate pe dispozitiv
- Schimbare cameră frontală/spate
- Interfață adaptivă pentru telefon și desktop
- Cache offline pentru interfață după prima încărcare

## Pornire
Camera necesită HTTPS sau localhost.
1. Descarcă și dezarhivează proiectul.
2. Publică fișierele pe GitHub Pages sau alt hosting HTTPS.
3. Deschide adresa pe Android și permite accesul la cameră.
4. Folosește „Instalează aplicația” dacă browserul oferă opțiunea.

Pentru testare pe calculator: rulează un server local în acest director, de exemplu `python -m http.server 8000`, apoi deschide `http://localhost:8000`.

## Limite importante
Acesta este un prototip software pentru camere standard. Filtrele de noapte sunt efecte vizuale asupra imaginii vizibile; nu oferă termoviziune, infraroșu real, SWIR, zoom optic, măsurarea distanței, coordonate/altitudine sau tracking AI. Aceste funcții necesită senzori, optică, calibrare și/sau backend compatibil. Înregistrarea se face vizibil prin interfață și numai după acordarea permisiunii camerei.

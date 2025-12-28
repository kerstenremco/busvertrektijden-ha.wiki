De Bus Vertrektijden-integratie voor Home Assistant bestaat uit twee delen: de **integratie**, die periodiek de gegevens ophaalt, en de **card**, die het mogelijk maakt om de busvertrektijden weer te geven op het dashboard.

> [!WARNING]  
> De installatie verloopt via [HACS](https://www.hacs.xyz/). Zorg ervoor dat HACS geïnstalleerd is op je Home Assistant-server.

## Installatie integratie
1. Voeg de repository `https://github.com/kerstenremco/busvertrektijden-ha/` toe als **Custom repository** onder HACS, met als type **Integration**.

   <img width="700" height="237" alt="i1" src="https://github.com/user-attachments/assets/139278b9-0224-4895-a17e-ba0cf78e13b8" />

2. Zoek vervolgens naar **Bus Vertrektijden** en download de integratie.  

   <img width="700" height="336" alt="i2" src="https://github.com/user-attachments/assets/9c2bba25-ffb2-4b67-8e81-9a7868388b0a" />

> [!NOTE]  
> Mogelijk moet Home Assistant worden herstart na de installatie.

3. Voeg daarna onder **Settings → Integrations** de integratie **Bus Vertrektijden** toe.  

   <img width="700" height="403" alt="i3" src="https://github.com/user-attachments/assets/074db2c0-45c8-451d-b891-0d4167e60aa9" />

4. Volg de stappen in de wizard om een bushalte toe te voegen.

5. Na het toevoegen van één of meerdere bushaltes is de data zichtbaar als entiteiten.  

   <img width="700" height="262" alt="i4" src="https://github.com/user-attachments/assets/e0d01851-0e4f-458e-988d-dc9eeef9293c" />

## Installatie card
1. Voeg de repository `https://github.com/kerstenremco/busvertrektijden-ha-card/` toe als **Custom repository** onder HACS, met als type **Dashboard**.

2. Zoek vervolgens naar **Bus Vertrektijden Card** en download de card.  

   <img width="700" height="421" alt="i5" src="https://github.com/user-attachments/assets/64bf14d7-f6e0-4267-babf-bfa343db63e1" />

3. Voeg de **Bus Vertrektijden card** toe aan je dashboard.  

   <img width="700" height="292" alt="i6" src="https://github.com/user-attachments/assets/56984176-e41f-4152-91da-9ffabd5cb07a" />

4. Selecteer de bushalte die je wilt zien (zoals ingesteld in de eerdere stappen) en het aantal aankomende ritten.  

   <img width="700" height="449" alt="i7" src="https://github.com/user-attachments/assets/4b67a68b-f4bc-4da3-ab86-63b090ec0307" />

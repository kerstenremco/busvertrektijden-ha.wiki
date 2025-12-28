De Bus vertrektijden integratie voor HomeAssistant bestaat uit 2 delen, de **integratie** welke de data periodiek ophaalt, en de **card** welke het mogelijk maakt om de bus vertrektijden weer te geven op het dashboard.

> [!WARNING]  
> De installatie verloopt via [HACS](https://www.hacs.xyz/). Zorg ervoor dat HACS geinstalleerd is op je HomeAssistant server.


## Installatie integratie
1. Voeg de repo `https://github.com/kerstenremco/busvertrektijden-ha/` toe als **Custom repositorie** onder HACS, met als type **Integration**.
<img width="700" height="237" alt="i1" src="https://github.com/user-attachments/assets/139278b9-0224-4895-a17e-ba0cf78e13b8" />

2. Zoek nu naar **Bus vertrektijden** en download de integratie.
<img width="700" height="336" alt="i2" src="https://github.com/user-attachments/assets/9c2bba25-ffb2-4b67-8e81-9a7868388b0a" />

> [!NOTE]  
> Mogelijk moet HomeAssistant worden herstart na de installatie.

3. Voeg nu onder **Settings -> Integrations** de integratie **Bus vertrektijden** toe.
<img width="700" height="403" alt="i3" src="https://github.com/user-attachments/assets/074db2c0-45c8-451d-b891-0d4167e60aa9" />

4. Volg de stappen in de wizard om een bushalte toe te voegen.

5. Na het toevoegen van een of meerdere bushaltes is de data zichtbaar als entitys.
<img width="700" height="262" alt="i4" src="https://github.com/user-attachments/assets/e0d01851-0e4f-458e-988d-dc9eeef9293c" />



## Installatie card
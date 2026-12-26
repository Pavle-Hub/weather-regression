# weather-regression
Projekat iz masinskog ucenja: predvidjanje prosecne dnevne temperature za naredni dan u gradovima.

Autori: Milutin Jovanovic, Pavle Petrovic

## Podaci

Izvor: [Global Historical Weather Data — World Cities](https://www.kaggle.com/datasets/mubashirulhassan00/global-historical-weather-data-95-world-cities)

Autor: Mubashir Ul Hassan  
Verzija skupa: 1  
Licenca: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Izvorni CSV fajlovi nalaze se u folderu `data/raw/`.
Fajlovi se čuvaju bez izmena; priprema podataka obavlja se kodom.

Fajl `global_weather_2015_2024.csv` sadrži dnevne podatke za **59 gradova**
u periodu 01.01.2015–31.12.2024 (215.527 zapisa), iako naziv skupa na Kaggle-u
navodi 95 gradova.

## Struktura

```
data/raw/        izvorni CSV fajlovi
notebooks/       weather_regression.ipynb (ceo postupak i rezultati)
requirements.txt zavisnosti
```

## Pokretanje

Potrebno: Python 3.13 ili 3.14.

Linux / macOS:

```bash
git clone <url-repozitorijuma>
cd weather-regression
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/weather_regression.ipynb
```

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter lab notebooks/weather_regression.ipynb
```

U Jupyter-u izabrati **Kernel → Restart Kernel and Run All Cells**.
Notebook se može pokrenuti iz korena projekta ili iz foldera `notebooks/`.

## Ponovljivost

- Svi postupci sa slučajnošću koriste `RANDOM_STATE = 42`.
- Test skup (2023–2024) izdvaja se pre analize i koristi samo za završnu evaluaciju.
- Verzije biblioteka fiksirane su u `requirements.txt`.

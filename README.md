# Projekt Wrokflow Django

# Preconditions 

- Do prawidłowego działania projektu potrzebny jest SECRET_KEY dodany w ustawieniach repozytorium 
- Lokalnie potrzbny jest python 3.14 

# Uruchomienie Lokalnie 

Terminal w root projektu:

Środowisko wirtualne:
- python3 -m venv .venv
- source .venv/bin/activate

Zainstalowanie zaleznosci 
- pip install -r requirements.txt

Migracja:
- python manage.py migrate

Uruchomienie serwera:
- python manage.py runserver

# Github Actions 

# ci.yml

Uruchamiany po każdym push oraz pull_request. Workflow:

* instaluje odpowiednią wersję Pythona,
* instaluje zależności projektu,
* wykonuje migracje bazy danych,
* uruchamia testy Django.

# lint.yml

Odpowiada za kontrolę jakości kodu. Wykorzystuje:

* Black – sprawdzanie formatowania kodu,
* Flake8 – analizę zgodności z PEP8,
* isort – sprawdzanie poprawności importów.

# tests.yml

Uruchamia testy z wykorzystaniem bazy PostgreSQL uruchomionej w github actions.

# security.yml

Przeprowadza analizę bezpieczeństwa projektu:

* Bandit – analiza kodu źródłowego,
* Safety – sprawdzanie podatności zależności.

# deploy.yml

Workflow deploy.yml buduje obraz Docker i publikuje go do GitHub Container Registry. Ostatni etap wymaga skonfigurowania docelowego środowiska na którym obraz będzie uruchomiony, którego nie mam, więc pominąłem ten krok.

# celery.yml

Przygotowuje środowisko z usługą Redis oraz umożliwia uruchamianie testów związanych z Celery.
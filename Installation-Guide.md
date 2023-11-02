# Installation Guide

Seguire questi passaggi per configurare ed eseguire Squirrel-lair localmente sul proprio sistema.

[🇮🇹 Sezione in Italiano](#-sezione-in-italiano) | [🇺🇸 English Section](#-english-section)

## 🇮🇹 Sezione in Italiano

1. **Clonare o Scaricare il Repository**

   E' possibile clonare il repository di Squirrel-lair o scaricarlo come file ZIP da [GitHub](https://github.com/SaraLittleSquirrel/Squirrel-lair---Tana-dello-scoiattolo). Una volta ottenuto il codice, estrarlo se si è scaricato un file ZIP.

2. **Scaricare XAMPP**

   Scaricare ed installare [XAMPP](https://www.apachefriends.org/index.html) sul proprio sistema. XAMPP è una soluzione server web che include Apache, MySQL, PHP, e altro ancora.

3. **Modificare il File `.env`**

   - Trovare il file `.env.example` nella directory del progetto.
   - Duplicare il file `.env.example` e rinominarlo in `.env`.
   - Aprire il file `.env` ed editare le impostazioni del database inserendo l'username e la password corretti per connettere il database al sito web.

4. **Popolare le Voci nel Database**

   - Con XAMPP installato, avviare i servizi Apache e MySQL.
   - Accedere all'interfaccia PHPMyAdmin tramite `http://localhost/phpmyadmin`.
   - Creare un nuovo database e nominarlo in base alla configurazione nel file `.env`.
   - Importare il file del database fornito o eseguire gli script SQL per popolare il database con le voci iniziali.

5. **Eseguire in Locale**

   - Nel terminale, spostarsi nella directory del progetto.
   - Eseguire il seguente comando per avviare il server di sviluppo locale:
     ```
     php artisan serve
     ```
   - Il sito web di Squirrel-lair sarà ora accessibile in locale all'indirizzo `http://localhost:8000`.

L'installazione e la configurazione di Squirrel-lair per lo sviluppo in locale sono state completate con successo. È possibile accedere al sito web in locale all'indirizzo `http://localhost:8000` per iniziare a esplorarne le funzionalità.

Si tenga presente che queste istruzioni possono variare in base alla configurazione del sistema e potrebbero richiedere dipendenze aggiuntive. Fare riferimento alla [documentazione ufficiale di Laravel](https://laravel.com/docs) per ulteriori dettagli.

## 🇺🇸 English Section

1. **Clone or Download the Repository**

   You can clone the Squirrel-lair repository or download it as a ZIP file from [GitHub](https://github.com/SaraLittleSquirrel/Squirrel-lair---Tana-dello-scoiattolo). Once you have the code on your system, extract it if you downloaded a ZIP file.

2. **Download XAMPP**

   Download and install [XAMPP](https://www.apachefriends.org/index.html) on your system. XAMPP is a web server solution that includes Apache, MySQL, PHP, and more.

3. **Modify the `.env` File**

   - Find the `.env.example` file in the project directory.
   - Duplicate the `.env.example` file and rename it to `.env`.
   - Open the `.env` file and edit the database settings to include the correct username and password to connect the database to the website.

4. **Populate the Database Entries**

   - With XAMPP installed, start the Apache and MySQL services.
   - Access the PHPMyAdmin interface via `http://localhost/phpmyadmin`.
   - Create a new database and name it according to your configuration in the `.env` file.
   - Import the provided database file or execute SQL scripts to populate the database with initial entries.

5. **Run Locally**

   - In the terminal, navigate to the project directory.
   - Run the following command to start the local development server:
     ```
     php artisan serve
     ```
   - The Squirrel-lair website should now be accessible at `http://localhost:8000`.

You've successfully installed and configured Squirrel-lair for local development. You can access the website locally at `http://localhost:8000` and begin exploring its features.

Please note that these instructions may vary based on your system configuration, and additional dependencies may be required. Refer to the [official Laravel documentation](https://laravel.com/docs) for more details.

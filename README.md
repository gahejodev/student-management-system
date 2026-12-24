# ClassTrack

A browser-based school record demo for practicing student lists, attendance and marks. It uses HTML, CSS and JavaScript and does not need a server.

## What it does

- Add students and check for duplicate roll numbers in the same class.
- Search records by student name, roll number or class.
- Mark attendance for a selected date and filter by class.
- Enter marks and calculate percentages.
- Export results as CSV and save a JSON backup.

## Run it

Open `index.html` in a recent browser. Records are saved in that browser using localStorage.

## Please note

This is a portfolio demo, not a secure school database. Student information is stored locally without encryption, and it is not synced between devices. Clearing browser data can remove the records. JSON backup export and validated backup import are available. Data updates are written transactionally: if browser storage fails, the previous saved dataset is retained. Please use sample data rather than real student details.

## License

MIT. See [LICENSE](LICENSE).
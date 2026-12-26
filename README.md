# Anniversaires

A small web page listing the birthdays of family and friends, with ages and the number of days until the next one. The interface is in French and can be installed on a phone's home screen.

## Usage

- Sort by next birthday, age or name.
- Tap a parent's name on a child's card to jump to that parent.
- Search by name, accents optional. Searching for a parent also shows their children.
- "Calendrier" downloads the birthdays currently shown as an `.ics` file: yearly events with a reminder at 9:00. Import it again after new birthdays are added.
- Today's birthdays are highlighted.
- Dark mode follows the device setting.

## Add a birthday

Add an entry to `dobs.json`:

```json
{
  "name": "Léon",
  "father": "Marc",
  "mother": "Miko",
  "dob": "2023-06-09"
}
```

- `name` must be unique (e.g. `Esther D`, `Esther F`).
- `dob` uses the `YYYY-MM-DD` format.
- `father` and `mother` are optional, but go together and must match the `name` of existing entries.

## Run locally

There is no build step. The page loads `dobs.json` with `fetch`, so it needs a web server rather than being opened as a file:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

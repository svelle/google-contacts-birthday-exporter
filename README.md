# Google Contacts Birthday Exporter

A simple, privacy-focused web application that extracts birthdays from your Google Contacts CSV export and generates an iCalendar (.ical) file for importing into Google Calendar or any other calendar application.

## Features

- **100% Client-Side Processing** - All data processing happens locally in your browser. Your contact information never leaves your computer.
- **Simple & Intuitive** - Just drag and drop your CSV file or click to upload
- **Privacy First** - No server uploads, no data collection, no tracking
- **iCalendar Format** - Generates standard .ical files compatible with Google Calendar, Apple Calendar, Outlook, and more
- **Recurring Events** - Creates yearly recurring birthday events so you never forget

## How to Use

### Step 1: Export Your Google Contacts

1. Visit [contacts.google.com](https://contacts.google.com) on your desktop
2. Click the **Export** button in the left sidebar
3. Select **Google CSV** format
4. Click **Export** and save the file

![Export contacts button location](export_contacts.png)

### Step 2: Generate iCalendar File

1. Open `index.html` in your web browser (or visit the [live demo](https://svelle.github.io/google-contacts-birthday-exporter/))
2. Upload your `contacts.csv` file (drag & drop or click to select)
3. Review the extracted birthdays
4. Click "Download iCalendar File" to get your `birthdays.ical`

### Step 3: Import to Google Calendar

1. Go to [Google Calendar](https://calendar.google.com)
2. Click the **Settings** gear icon → **Settings**
3. Click **Import & Export** in the left sidebar
4. Click **Select file from your computer**
5. Choose the `birthdays.ical` file you just downloaded
6. Select which calendar to add the birthdays to
7. Click **Import**

## Privacy & Security

This tool is designed with privacy as the top priority:

- **No server communication** - The entire application runs in your browser
- **No data storage** - Nothing is saved or cached
- **No analytics or tracking** - Your data stays with you
- **Open source** - Review the code yourself

## Technical Details

- Single HTML file with embedded CSS and JavaScript
- Uses the File API for local file processing
- Generates RFC 5545 compliant iCalendar files
- Creates `VEVENT` entries with `RRULE:FREQ=YEARLY` for recurring birthdays

## Browser Compatibility

Works in all modern browsers that support:
- File API
- FileReader
- Blob API

Tested on Chrome, Firefox, Safari, and Edge.

## License

MIT License - Feel free to use, modify, and distribute.

## Contributing

Found a bug or have a suggestion? Please open an issue on [GitHub](https://github.com/svelle/google-contacts-birthday-exporter).

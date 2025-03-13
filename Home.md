# LocalizedDateTime - Laravel Nova Component

## Introduction

LocalizedDateTime is a Laravel Nova field that enhances date-time selection with:
- Localization support (formats, first day of the week, translated texts)
- Date and DateRange support
- Configurable presets (Today, This Month, Last Month, etc.)

This project is open-source and welcomes contributions.

---

## Installation

### 1. Install via Composer
```bash
composer require sinensia/localizeddatetime
```

### 2. Install Required PHP Extensions
Ensure your system has the required PHP extensions **bcmath** and **zip**.

```bash
sudo apt update
sudo apt install php-bcmath php-zip -y
```

Verify they are enabled:

```bash
php -m | grep -E "bcmath|zip"
```

### 3. Install JavaScript Dependencies
Run:

```bash
cd nova-components/Localizeddatetime
npm install && npm run build
```

---

## Configuration

You can pass the following options when adding the field in Nova:

```php
LocalizedDateTime::make('Event Date')
    ->withMeta([
        'locale' => auth()->user()->locale ?? config('app.locale'),
        'firstDayOfWeek' => 1,
        'dateFormat' => 'dd/MM/yyyy HH:mm',
        'enableTimePicker' => true,
        'range' => true,
        'showShortValue' => false,
        'presetRanges' => [
            ['label' => 'Today', 'range' => [now(), now()]],
            ['label' => 'This Month', 'range' => [now()->startOfMonth(), now()->endOfMonth()]],
            ['label' => 'Last Month', 'range' => [now()->subMonth()->startOfMonth(), now()->subMonth()->endOfMonth()]],
            ['label' => 'This Year', 'range' => [now()->startOfYear(), now()->endOfYear()], 'slot' => 'yearly'],
        ],
    ])
```

---

## Usage

Once installed, you can use LocalizedDateTime in any Nova resource:

```php
use Sinensia\LocalizedDateTime\LocalizedDateTime;

public function fields(Request $request)
{
    return [
        LocalizedDateTime::make('Published At')
            ->withMeta([
                'locale' => auth()->user()->locale ?? config('app.locale'),
                'dateFormat' => 'dd/MM/yyyy HH:mm',
            ])
    ];
}
```

---

## Troubleshooting

### 1. Installation Issues
- Ensure you have PHP 7.3+ or 8.0+.
- Check that the required extensions (bcmath, zip) are installed.

### 2. Date Format Not Changing
- Ensure you're passing 'locale' and 'dateFormat' correctly in `withMeta()`.
- Clear Nova’s cache:

```bash
php artisan nova:publish
php artisan cache:clear
```

### 3. Missing Translations
- Ensure your locale is set correctly in Laravel (`config/app.php`).
- Check if `@vuepic/vue-datepicker` supports your language.

---

## Contributing

1. Fork the repository.
2. Create a new branch (`feature/new-feature`).
3. Commit your changes.
4. Submit a Pull Request.

---

## License

LocalizedDateTime is licensed under the MIT License.



# Cocktails by ingredient (PHP CLI exercise)

A small coding exercise: a PHP command-line script that takes a comma-separated list of ingredients and prints the names of cocktails that use them, using the public [TheCocktailDB](https://www.thecocktaildb.com/) API.

## How it works

`solution.php`:

1. Splits the first command-line argument on commas.
2. For each ingredient, calls TheCocktailDB's `filter.php?i=<ingredient>` endpoint with cURL.
3. Collects the `strDrink` names from the JSON response, de-duplicates them with `array_unique`, and prints them one per line.

## Usage

Requires PHP with the cURL extension and network access.

```bash
php solution.php "Gin,Anis"
```

Pass the list as a single argument (quoted, no spaces after commas). Ingredients are not trimmed or URL-encoded, so `Gin, Anis` would look up `" Anis"`.

## Known limitations

- The accumulated list is printed after each ingredient, so with several ingredients earlier names are printed more than once.
- Results are the union of all ingredients (cocktails containing any of them), not the cocktails containing all of them.
- No error handling for failed HTTP requests or missing arguments.

# Poker Algorithm for PHP

English | [简体中文](README-CN.md)

A small PHP library that deals cards, evaluates hands and ranks players for three poker games:

| Game | Class | Rules (in Chinese) |
|:--|:--|:--|
| Texas Hold'em | `Goodspb\PokerAlgorithm\Games\Texas` | [doc/texas.md](doc/texas.md) |
| Niu Niu (牛牛, "Bull Bull") | `Goodspb\PokerAlgorithm\Games\NiuNiu` | [doc/niuniu.md](doc/niuniu.md) |
| San Gong (三公, "Three Face Cards") | `Goodspb\PokerAlgorithm\Games\SanGong` | [doc/sangong.md](doc/sangong.md) |

## Installation

Requires PHP 5.5 or later. There is no tagged release yet, so install the `master` branch:

```bash
composer require goodspb/poker-algorithm:dev-master
```

## Cards

A card is an array with a `number` and a `color` (suit):

```php
['number' => 1, 'color' => 4] // Ace of spades
```

- `number`: `1` (Ace) to `13` (King)
- `color`: `4` spades, `3` hearts, `2` clubs, `1` diamonds

## Usage

### 1. Texas Hold'em

```php
<?php
include __DIR__ . '/vendor/autoload.php';

$texas = new \Goodspb\PokerAlgorithm\Games\Texas();
// Deal hole cards for 2 players, plus the community cards
$texas->generate(2);
$players = $texas->getPlayersCards();
var_dump($players, $texas->getPublicCards());

// Compare the best five-card hands of the two players
print_r($texas->comparePlayer($players[1], $players[2]));
```

In the returned array, `result` is `-1` if the first player wins, `1` if the second player wins, and `0` for a tie. `player_1` and `player_2` hold each player's best hand and its type.

### 2. Niu Niu

```php
<?php
include __DIR__ . '/vendor/autoload.php';

$niu = new \Goodspb\PokerAlgorithm\Games\NiuNiu();
// Deal 5 random cards to each of 3 players
$niu->generate(3);

// Evaluate the hands and print the players, strongest hand first
print_r($niu->execute());

// Print the cards left in the deck
// var_dump($niu->getRound());
```

You can also set a hand yourself instead of calling `generate()`. Cards that are no longer in the deck are skipped, so make sure each card is used only once:

```php
$niu->setPlayerCard(1, [
    ['number' => 1, 'color' => 4],
    ['number' => 2, 'color' => 4],
    ['number' => 3, 'color' => 4],
    ['number' => 4, 'color' => 4],
    ['number' => 5, 'color' => 2],
]);
```

### 3. San Gong

```php
<?php
include __DIR__ . '/vendor/autoload.php';

$sanGong = new \Goodspb\PokerAlgorithm\Games\SanGong();
// Deal 3 random cards to each of 3 players
$sanGong->generate(3, 3);

// Evaluate the hands and print the players, strongest hand first
print_r($sanGong->execute());
```

## Contributing

Issues and pull requests are welcome.

## License

[MIT](LICENSE)

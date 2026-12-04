# Sentimental Journey (PlayStation) English translation v1.0

An unofficial fan translation patch for **Sentimental Journey** (センチメンタルジャーニー).
It contains only the changes to the game's disc image, not the game. You need your own
disc image of **Sentimental Journey (Japan)**.

Sentimental Journey is a board game for one to four players, set in the world of Sentimental
Graffiti. Four boys travel a board map of Japan, and the twelve girls they once knew are somewhere
on it. Invite one of them on a trip with a plan card, reach the cities on the card in good time,
and her affection grows. Cards help you and hinder the others, and Hanako chases everyone, and whoever
she catches is sent to Hanako Island.

Sentimental Journey is a spin-off of Sentimental Graffiti. The English patch for Sentimental
Graffiti (PlayStation) is here: [Sentimental Graffiti English translation](https://github.com/suddenlythis/sentimental-graffiti-psx-english).

**[Download the patch (v1.0)](https://github.com/suddenlythis/sentimental-journey-psx-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/title-jp-vs-en.webp" width="640" alt="The title logo animation, Japanese on the left and English on the right: SENTIMENTAL flies in along the arc and JOURNEY appears below, as in the original.">
</p>

## Progress

Version 1.0: all the text and the pictures with text are translated.

| Area | Status | Details |
|---|---|---|
| English text system | Done | The game's text routine draws a proportional English font. A message box holds three lines |
| Board text | Done | Turns, dice, squares, events, shops, the auction, shrines, Hanako and Hanako Island. About 3,000 text entries in the whole game |
| Heroines | Done | All twelve heroines' lines: meetings, invitations, talks during a trip, home-town visits, dates, heroine skills, partings and the end-of-game verdicts. About 800 entries, almost 2,000 message pages |
| Cards and plan cards | Done | Every card and plan card name and description |
| Menus and system text | Done | The title menu, player setup, name entry, the board menu, Info pages, Options, save and load, and the memory-card messages |
| Mini-games | Done | All three mini-games and their result screens |
| End of the game | Done | The results, the 60 verdict speeches (twelve heroines, five ratings each), the rating screens and the end-of-game save |
| Staff roll | Done | Every heading and name |
| Extras | Done | The heroine gallery, the event gallery and the mini-games menu |
| Pictures with text | Done | 93 pictures redrawn in English: the title logo, 39 event cards, the twelve heroine profile cards, the board's city tiles and name plates, the menus, the result screens and more |
| Tested on | DuckStation | Not tested on real hardware |

Details are in [What is in English](#what-is-in-english),
[What was changed in the game](#what-was-changed-in-the-game),
[Not translated](#not-translated) and [Known issues](#known-issues) below.

## About the game

| | |
|---|---|
| Released | 23 September 1998, Japan only |
| Publisher | Banpresto |
| Developer | Banpresto, Marcus and Cool Kids (staff roll) |
| Original work | Marcus |
| Director | Masahiko Nakata (staff roll) |
| Character design | Kokomahi |
| Players | 1 to 4 (Multi Tap supported) |
| Platform | PlayStation |
| Product code | SLPS-01473 |

It was never released outside Japan. As far as we know, it has not been translated into English
before.

**The game.** Banpresto calls it a "romance board game". It shares its twelve heroines and their
voices with Sentimental Graffiti and the anime Sentimental Journey. Each player is one of four boys, Seiji, Tsutomu, Naoya and Satoshi
(the names can be changed), and any of them can be played by the computer.

**How it plays.** Roll the die and move across a map of Japan and its prefectural capitals,
from Sapporo to Kagoshima. When you pass a girl who is on her own, you can invite her on a trip by showing her a plan
card. Each card names three to five cities. Reach them in good time and she grows fonder of you.
Complete the plan and she gives you her thanks before she sets off on her own again. Medals buy
cards and extra moves, cards attack the other players or protect you, and every heroine has a
skill of her own. Landing on a lovers' umbrella square lets you carve her name into it. After the
players, Hanako takes her turn, and anyone she catches is sent to Hanako Island. The game ends
when a player has completed trips with the set number of girls. Then every heroine says what she
thought of each player, and the highest total of affection wins.

**The heroines.** Honoka Sawatari (Sapporo), Taeko Adachi (Aomori), Emiru Nagakura (Sendai),
Asuka Hoshino (Yokohama), Miyuki Hosaka (Kanazawa), Rurika Yamamoto (Nagoya), Wakana Ayasaki
(Kyoto), Kaho Morii (Osaka), Manami Sugihara (Takamatsu), Yuu Nanase (Hiroshima), Chie Matsuoka
(Fukuoka) and Akira Endo (Nagasaki). Their voices are Mariko Suzuki, Junko Okada, Ai Maeda, Asami
Okamoto, Yuki Makishima, Hiromi Konno, Michiko Oda, Yukiko Mannaka, Machiko Toyoshima, Yuka
Nishiguchi, Chizu Yonemoto and Urarako Suzuki. Hanako is voiced by Hiromi Ishikawa.

## Screenshots

| | |
|---|---|
| ![The title screen with the English logo, the buttons 'New Game', 'Extras' and 'Continue', and the copyright line '(C) Marcus/Sunrise/Banpresto/Mitsubishi Corp.'](screenshots/01-title.png) | !['How Many Players?' with one player and three computer players.](screenshots/02-players.png) |
| ![Name entry with the English letter grid.](screenshots/03-name-entry.png) | ![The 'Turn Order!' screen: '1st: Seiji 2nd: Satoshi 3rd: Tsutomu 4th: Naoya. That's the order!'](screenshots/04-turn-order.png) |
| ![The twenty cards before they are bagged: 'Cards give you an edge on your trips.'](screenshots/05-cards.png) | ![Seiji's turn on the board, with the status bar and the menu: 'Move', 'Cards', 'Heroine', 'Map', 'Info' and 'Options'.](screenshots/06-board.png) |
| ![The heroines take their places at the start: 'Honoka: I'm in Kobe!'](screenshots/07-heroine-start.png) | ![Chie on the board: 'Huh? Is that... Yep, it's you. Long time no see! How've you been?'](screenshots/08-meeting.png) |
| ![Choosing a heroine to invite from the 'Free Girls' panel, under 'Invite on Trip'.](screenshots/09-free-girls.png) | ![Rurika: 'Really? Lucky! Never hurts to ask. So, are you headed anywhere right now?'](screenshots/10-invitation.png) |
| ![The 'Dropped Cards' event card: 'You drop all your cards and plan cards.'](screenshots/11-event-card.png) | ![The card shop: 'The price is 2 medals. Buy "Medal Donation"?' with the plan card's description.](screenshots/12-card-shop.png) |
| ![The lovers' umbrella with Rurika: 'For 50 affection, you can carve your lovers' umbrella into the "Stone Monument". Carve it?'](screenshots/13-lovers-umbrella.png) | ![Hanako Island, under the 'Welcome to Hanako Island!' sign.](screenshots/14-hanako-island.png) |
| ![Hanako in her room: 'Let me see... If I tweak it like so, it'd make a "Haniwa"-style ornament.'](screenshots/15-hanako.png) | ![The movie date mini-game: 'The Pig, the Zombie, the God and the Peach'.](screenshots/16-movie-mini-game.png) |

## How to Patch

In short, patch your `Sentimental Journey (Japan).bin` with the `.xdelta` file, keep the file
name, and open your usual `.cue`.

Full instructions, with the checksums to verify your image and the result, are in
[INSTALL.md](INSTALL.md).

Start a new game. A save state made on the Japanese game keeps the old program and text in memory,
so boot the game fresh instead.

## About this translation

**Tone.** The heroines' lines are short and warm, and each girl sounds as she does in Sentimental
Graffiti. The board-game text reads like a friendly, slightly cheeky game announcer, as the
Japanese does.

**Voices.** Each heroine keeps the voice the Japanese gives her. Emiru calls herself "Emiryun" and
the player "Darling". Kaho speaks Osaka-style, Wakana keeps her formal Kyoto manners, Chie is
blunt and Manami is shy and careful. Regional speech is shown by word choice and rhythm, not by
phonetic spelling. A heroine's talks during a trip, her parting words and her verdict at the end
use the same key words, so what she says on the road comes back at the end.

**Names.** Names are given name first, as English speakers expect. The heroines' names are spelled
as in the official English release of the anime *Sentimental Journey* and in the Sentimental
Graffiti translation. Real places use their usual English names.

**No honorifics.** There are no Japanese honorifics. Hanako's own title for herself is "Lady
Hanako".

**Heartache.** The word *setsunasa* is "heartache", as in the Sentimental Graffiti translation. The
Heartache Card breaks into four letter cards. In the Japanese their four kana spell *setsunasa*.
In English they are A, C, H and E, and spell ACHE.

**Voices.** The Japanese voice acting is kept.

## What is in English

- All the board text: turns, dice and movement, every kind of square, the lucky, unlucky and
  global events, the shops, the auction house, the shrines, card attacks and defenses, and the
  messages between turns.
- All twelve heroines' lines: meetings on the board, invitations and refusals, the talks during a
  trip, home-town visits, dates, the heroine skills and the plan effects, partings, the lovers'
  umbrella events.
- Every card and plan card, with its description.
- Hanako, Hanako Island and everything on it: Hanako's room and her tributes, Hanako & Co. and its
  clerk, and the Hanako techniques.
- The three mini-games and their result screens, including the movie date and the duel.
- The end of the game: the results and standings, the verdict speeches of all twelve heroines for
  all five ratings, the rating screens, and the end-of-game save.
- The staff roll, with every heading and name.
- Extras: the heroine gallery, the event gallery and the mini-games menu.
- Menus and system messages: player setup, name entry, the board menu (Move, Cards, Heroine, Map,
  Info, Options), the Info pages and heroine profiles, Options, save and load, and the
  memory-card messages.
- 93 pictures with text, redrawn in English: the title logo and title buttons, the player setup
  and options screens, the Extras screens, 39 event cards and the EVENT logos, the Heartache
  letter cards, the twelve heroine profile cards, the board's city tiles, city name plates and
  heroine markers, the Hanako Island sign, the result, ranking and "I hate you" screens, the
  congratulations banners, the mini-game screens, the title card of the film in the movie date,
  and signs in several pictures. Pictures that appear on the disc more than once were patched in
  every copy.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws
its text. Nothing about the rules, the board or the content was changed.

Text
- The game's text routine now draws a proportional English font. A message box holds three
  lines, and the speaker's name is shown at the start of the first.
- Some labels are drawn as fixed-size pieces. Where an English word is shorter or longer than the
  Japanese, an invisible spacing character keeps the piece the right size, so no letter is cut
  off and nothing left over from an earlier screen shows through.
- Five long heroine talks (Yuu, Akira, Asuka, Emiru and Rurika) were shortened a little. In
  English they would have gone past the longest message the game can hold.
- A page that is too long for one box is split after a sentence, so no box holds a single word.

Interface
- Name entry has an English letter grid, with up to 8 letters for each name.
- The title logo was rebuilt in English, with SENTIMENTAL along the arc, JOURNEY below
  and the same animation.
- The destination panel, where you pick a city from a list, draws each city name at its own
  width, so long names such as Utsunomiya fit.
- The plan strip on the board's status bar, which lists the cities on your plan card, was redrawn
  so that long city names fit and are not cut off.
- The city names are kept in a small new file on the disc, together with English text that did not
  fit in its old place. It takes space from the padding file at the end of the disc, so the disc
  image stays the same size.

## Not translated

- The voices and the songs.
- The opening movie has no text, and it was not changed.
- The Options labels "A I", "S E", "B G M" and "C O M" are the original graphics. They are spaced
  full-width letters in the Japanese too.
- Two background pictures that are photographs of real shops keep their Japanese signs.

## Known issues

- On the name-entry screen the cursor box overlaps the last letters of a 7-letter name, such as
  the default name "Tsutomu". The screen counts letters in wide Japanese cells.
- Saves made with the Japanese game were not tested. Start a new game.

If you find a problem, please open an issue and say where in the game it happened, with which
heroine, and what the screen showed.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-04 | First release. All text, the staff roll, pictures with text |

---

This is an unofficial, non-commercial fan work. Sentimental Journey and everything in it belong to
their owners. The patch contains no game data that can be used without an original disc image.

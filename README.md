# FS Map Companion

A spoken map of the world for blind flight-sim pilots, used with a screen reader such as NVDA.
You move a cursor over the map with the keyboard; the app says what changes as you go, and sounds
place rivers and the sea around you. Question mark (Shift with /) lists every key.

This is a proof of concept for exploring geography by ear. It is not connected to the flight
simulator yet. You can explore without running a sim. Use headphones to hear directions clearly.

The app is in an early test (alpha): expect rough edges.

## Install

1. Open Releases and pick the newest app release (its tag starts with `v`).
2. Download `FSMapCompanionApp-win-Portable.zip` and unzip it into any folder you like.
3. Run `FS Map Companion.exe` in that folder. Windows may warn that the app is unknown: choose
   More info, then Run anyway.
4. The app says no map is installed and opens a window that offers it. Choose Download. It
   fetches the map (about 4 GB, and it needs about 12 GB free while it installs), says how far it
   is, and restarts with the map when it is done. A download that is stopped or broken goes on
   where it stopped: Help menu, Download map.

The app updates itself: Help menu, Check for updates. It also looks for an update when it starts,
and opens the update window when there is one. Your settings and the map stay where they are.
When a newer map comes out, the app opens the map window at start, after the update window if
there is an update too.

## A quick tour

### Move around and zoom

Start in grid mode: Up is north, Right east, Down south and Left west. Press two arrows together
to step diagonally: Left and Up is one step northwest, along the line the Q border key looks. Tap
for one step; hold an arrow, or two, to travel. A tap tells you what changed.
While you hold a key, you hear shorter names as you pass things, then where you are when you let go.

Shift+Up makes your step longer; Shift+Down makes it shorter. Think of this as zooming out and
in. Long steps are for crossing countries. Short steps let you explore a town or follow a river.
Smaller things become worth mentioning as you zoom in. Distances are in nautical miles unless you
choose kilometres or miles in the settings.

Tab switches to walk mode. Now Up goes forward, Down backwards, and Left and Right step sideways
without turning. Ctrl+Left and Ctrl+Right turn you to the next 45 degrees, Shift+Left and
Shift+Right turn 10 degrees, and Ctrl+Shift+Left and Ctrl+Shift+Right 1 degree. Directions and
sounds turn with you: ahead is the way you face. Alt+Up says your heading. In grid mode, ahead
is always north.

Tab again switches to aircraft mode, an early test of the flight simulator link (Microsoft Flight
Simulator 2020). The cursor jumps to your aircraft and moves with it about once a second, saying
what you cross as a held arrow key would. Ahead is the aircraft's nose, as in walk mode with the
heading coming from the simulator: the letters round S look ahead, to the right, behind and to
the left of the nose, directions are said in degrees, and the sounds are placed round the nose.
Entering says the heading once ("Aircraft mode, heading 087"); it is not said as it changes, but
Alt+Up says it, and Ctrl+Shift+Space with the rest of the state. The other keys work as in grid
mode. Moving the cursor yourself, with an arrow key or a jump, goes back to grid mode. Without the
simulator it says "No simulator" and stays north up, and follows once the simulator is there. Tab once more returns to grid mode;
Shift+Tab goes through the modes the other way.

### Get your bearings

Press the grave accent key (`) for a full description of where you are. The number row reads
one level at a time: 1 is usually the country, followed by its state or county, municipality,
town and district. The number of levels varies by country. F reads the height of the
ground where you are, or at sea the depth, and the full description ends with it. Ctrl+F says
the highest ground within one step around you, the square one step across: how high, how far
and which way, or "here" when you are on it; at sea the shallowest, as a depth. The cursor stays
put. All three need the height data. Shift+Space reads your coordinates; Ctrl+Shift+Space reads your mode, heading, step size and active overlays.

For a quick look towards something, use the letters around S. W looks north, D east, X south
and A west; Q, E, Z and C look into the corners. S asks for the nearest border in any direction.
These keys ask a question without moving you. In walk mode, W looks ahead, D right, X behind
and A left.

- A letter alone finds the next coast, country or sea.
- Shift with it adds states and counties, smaller bays and lakes.
- Ctrl with it looks down to municipalities.
- Alt with it finds a chosen kind of thing. It starts on rivers; Alt+PageDown and Alt+PageUp
  change the kind. Alt+S asks for the nearest of that kind in any direction. Alt with a letter
  says its own direction, such as "east" or "to the right", only for what lies on your way: keep
  going and you cross it. Something found off to the side is said where it really is, such as
  "east-northeast" or in degrees. Of something on your way and something off to the side, the
  nearer is said. Every kind looks as
  far as the Scanner far reach setting, over sea and land alike, and beyond that says there is
  none within that distance. Seas and bays asked from the sea answer with the next sea or bay,
  across any land between. The last kind is Height: it finds the nearest ground that way 1,000
  feet (250 metres) higher or lower than where you stand, and says its height, how far and which
  way; the sea floor does not count. It needs the height data.

For example, D might tell you the sea is east, while Ctrl+D finds the edge of your municipality
before you get there. These answers stay the same when you change zoom or overlays.

### Listen to the shape of the map

The sea surrounds you at sea and comes from its direction when you are on land. Land has a faint
sound of its own. Nearby rivers sound from their directions, moving around you as you travel.
Close to a river, you hear where it runs on ahead and behind. Try shorter steps and move towards
the sound to follow a bend. A large river is louder than a small one at the same distance.

Short sounds mark the coast, a country border and a border inside a country as you cross them;
another marks a whole degree of latitude or longitude.
Silence does not mean there is nothing there: only a few nearby features sound at once, and
many kinds of thing have no sound yet.

Overlays choose what gets mentioned and heard as you move:

- Ctrl+1 switches Political on or off: states, counties, municipalities and towns.
- Ctrl+2 switches Water on or off: rivers and lakes, with smaller ones included as you zoom in.
- Ctrl+3 switches Transport on or off: motorways, trunk and main roads, named and heard from where
  they run, with a sound when you cross one; and railways, named when you cross one and heard as a
  passing train.
- Ctrl+4 switches Terrain on or off: mountain ranges and peaks, named when wide enough for your
  step (a peak counts by its height), and one soft constant tone whose pitch is the height of the ground
  under you, low for low and high for high, lower than the sea's note below sea level. At sea it
  follows the sea floor instead: lower the deeper the water. A lake has the height of its
  shore; on the few deep lakes whose floors are known (Baikal, the Great Lakes) the tone sinks
  with the depth as at sea, and F says the depth. When you stop after holding a key, the height comes first:
  "54 metres. Sweden, Västra Götaland County". A single step says the height first when the
  number is not the one last said, rounded to three figures. While you hold a key, crossing a
  height line says it, "500 metres", among the names and after them: the lines are 50 metres
  (200 feet) apart at steps up to half a mile, 100 (500) at 1 and 2 miles, 250 (1,000) at 5 and
  10, 500 (2,000) at 25, and 1,000 (3,000) at 50 and 100. A step that went over ground at least
  one line higher than both its ends says the top: "Passed 2,880 metres". At sea no height is
  said. Round you, short clicks tell where the ground rises or falls: each eighth of the compass
  where the ground within hearing reach is one height line higher or lower than where you stand
  clicks from where that begins, one click at a time, clockwise from north, then a short pause,
  round and round, whether you move or stand. Louder is nearer. The click's pitch is the tallest
  ground that way, or the lowest where it falls, on the same scale as the tone. At most four
  directions click, the nearest; on level ground none. It needs the height data. Shift+F picks
  which ground clicks: higher ground only (for climbing a range), lower ground only, both (at
  first), or off; the app says the choice and remembers it. The Options menu has the same choice.
- Several can be on. With none on, you get a general view: countries, seas, big cities, motorways
  and the largest rivers and lakes. Even with Water off, rivers at least 300 km long and lakes of
  at least 100 square kilometres still count.

Overlays affect what the map tells you by itself. You can always ask about everything else.

### Find somewhere and go there

The scanner is a list of things around your cursor. PageDown and PageUp browse its items,
nearest first. Ctrl with those keys changes category: Places, Water, Land or Transport; Shift
with them changes kind within that category, such as cities, rivers or railways. Coming back to a
category lands on the kind you last picked in it, until the app closes. End repeats the current item and its distance.
Home jumps to it. On an area, Home goes to the nearest point; press it again once inside to
reach its centre. Backspace returns to where the last jump started.

Delete scans again from your new position. Alt+Home increases the search range; Alt+End reduces
it. This range is separate from your step size.

Ctrl+Home searches for a name nearby; Ctrl+Shift+Home starts a search of the whole map. Browse the
results with PageDown and PageUp, then press Home to go. You can also enter coordinates in the
search box to jump straight there.

Try searching the whole map for a place you know. Jump there, shorten the step, then ask what
lies north or east. Switch Water on and listen as you move. Save somewhere you want to return
to with Shift+B. B makes a temporary bookmark until you close the app. Bookmarks are the
scanner's last category; Ctrl+B edits or deletes the selected bookmark.

Question mark opens the full key list. Ctrl+comma opens settings; the reference below explains
the controls for speech, movement and sound.

### When something goes wrong

Each time the app runs it writes a log file: the keys pressed, what was spoken, and any error in
full. Log folder in the Help menu opens the folder, `%APPDATA%\FSMapCompanion\logs`. The files are
named by the time the app started, and the newest 100 are kept. When you report a problem, send
the file from the run where it happened.

### What is unfinished

This is a working experiment, with two overlays and sound still being worked out. Towns
and cities have no sound yet. There is no height, road or aviation information, no airports,
and no connection to the simulator.

The map has gaps and oddities. One river may appear under two names, and dry riverbeds count as
rivers. Empty desert can be empty of names too.

## Settings

Ctrl with comma opens the settings. They are saved in `settings.json` in
`%APPDATA%\FSMapCompanion`. Many are first guesses, meant to be tuned by ear.

### General

- **Speech speed, characters per second**: roughly how fast your screen reader speaks. While you
  hold a key, the app reckons from it when a name has been said and the next may follow. Raise it
  if there are pauses between names; lower it if names are cut short.
- **Held keys do not cut speech**: on, Windows' repeats of a key held on the map are kept from the
  screen reader, so they do not cut each name short; a new key press still stops speech. Turn it
  off if another program that watches the keyboard misbehaves while you hold a key.
- **Speak only when focused**: on, the app speaks only while its own window has the focus, so
  it stays quiet while you fly with the simulator in front; what it would have said meanwhile is
  dropped, not saved up. The sounds play on. Off at first. F5 and the Options menu switch it too.
- **Names**: which name of a place is spoken. English is the English name where the map has one,
  else the local one; Local is the name as written where the place is.
- **Say position in lists**: whether each item of a list, such as the scanner's, ends with its
  place in the list, such as "3 of 12".
- **Check for updates at start**: look for a new version of the app, and a newer map, a moment
  after starting, and say so only
  if there is one.
- **Include test releases**: updates include test versions, not only finished ones.
- **Start at**: where the cursor is when the app opens. Fixed place is Trollhättan in Sweden, or
  the place in `StartPosition` in the settings file. Last position is where the cursor was when
  you last closed the app. Random town is a city or town anywhere in the world, each as likely as
  the next, so you land somewhere with a name; the app says it first. Without a map it is the
  fixed place.

### Map

- **Headings**: true or magnetic, for every heading and bearing said in degrees: walk mode's
  heading, the aircraft's, Alt+Up and "7 nautical miles at 084 degrees" (with Directions on Bearing). Magnetic is from the
  World Magnetic Model where the cursor is, and on the aircraft from the simulator, so it matches
  the cockpit; with magnetic, walk mode's 45-degree turns land on round magnetic numbers. Compass
  words such as "northeast", the map and the sounds stay true. True at first. The Options menu has
  it too.
- **Directions**: how a direction is said when you have a heading (walk mode, and aircraft mode on
  the nose). Bearing, the start, is from north, true or magnetic as Headings says: "7 nautical
  miles at 084 degrees". Relative is from your heading, in whole degrees: "7 nautical miles, 30
  degrees right", "120 degrees left", or just "ahead" or "behind". It covers every direction said:
  the scanner, bookmarks, where am I, the highest ground and the Alt keys. Alt+Up still says the
  heading. Grid mode keeps north, east and the rest either way. The Options menu has it too.
- **Distance unit**: nautical miles, kilometres or miles, for every distance spoken. Each unit
  has its own step sizes and scanner ranges in round numbers, reaching about as far as the
  nautical miles do:
  - Steps in nautical miles: 0.1, 0.25, 0.5, 1, 2, 5, 10, 25, 50 and 100.
  - Steps in kilometres: 0.2, 0.5, 1, 2, 5, 10, 20, 50, 100 and 200.
  - Steps in miles: 0.1, 0.3, 0.6, 1, 2, 5, 10, 30, 60 and 120.
  - Scanner ranges in nautical miles: 2, 5, 10, 25, 50, 100 and 200.
  - Scanner ranges in kilometres: 5, 10, 20, 50, 100, 200 and 400.
  - Scanner ranges in miles: 2, 5, 10, 30, 60, 120 and 240.

  A change keeps you where you are, on the same place in each list: a 5 nautical mile step
  becomes 10 kilometres or 5 miles. Settings that are a distance show in it too. The lists can be
  changed in the settings file: `StepSizesNauticalMiles` and `ScannerRangesNauticalMiles`, and for
  the other units `StepSizesInUnits` and `ScannerRangesInUnits`, each as long as the nautical-mile
  list. A unit without a list of its own uses the nautical-mile one, converted.
- **Height unit**: feet or metres, for every height spoken.
- **Starting step size**: the step the cursor starts with, from the step sizes Shift with Up and
  Down move between.
- **Held key steps per second**: how fast the cursor steps while you hold an arrow key. A held key
  says names only, the most important first; when you let go, it says where you are.
- **Passed places said down to level**: while you hold a key, a place you went right through
  before it could be named is said as "Passed Denmark". 1 does so for countries and seas only, 2
  for the level under them too, and so on; 0 never.
- **Walk mode turn**: how many degrees Shift with Left or Right turns in walk mode.
- **Walk mode fine turn**: how many degrees Ctrl and Shift with Left or Right turn in walk mode.
- **Announce changes down to level**: how far down where you are a step announces changes. 1 is
  the country, then the region, and so on down.
- **Smallest feature spoken, in steps**: a step speaks of what is at least this many steps wide
  (an area by the square root of its area, a river by its length, a town by its population, a
  peak by its height). Lower says more, higher less. Countries and capitals are always spoken;
  where am I, the number keys and the scanner are not limited by it.
- **Skip a level this wide against the one above, percent**: on a step, a level of where you are
  nearly as wide as the one above it is left out, as it names the same place twice: Metropolitan
  France is 72 percent as wide as France, so at 70 it is skipped. 100 skips only a level as wide
  as the one above. Where am I and the number keys always say every level.
- **Scanner range**: how far the scanner looks, in the distance unit. Further takes longer in busy
  places. Alt with Home and End change it too.
- **Scanner far reach**: beyond the range, the scanner always offers the nearest few towns and
  cities up to this far. 0 offers nothing beyond the range. Alt with a letter looks this far too,
  or as far as the scanner range if that is further.

### Audio

The sounds work like a camera above the map. The step size is the zoom: a small step is close to
the ground, a large step high above it. Rivers and the sea are placed around you, binaurally with
headphones: ahead, behind, to either side, and below. In grid mode, ahead is north; in walk mode,
the way you face; in aircraft mode, the aircraft's nose.

F3 turns all map sound up, F2 down, and F4 mutes it or brings it back; each says the new
volume in percent, or "Muted". F3 while muted brings back the volume before. Speech is never
changed.

There is as much sound at every step size, and as loud; the step size only decides what competes
for it. The sounds are balanced by importance: what lies near you is loudest, the crossing sounds
sit under it, and what you are on is the quiet background.

- What lies near you, placed where it is: a river, a city, a lake from its shore, the sea from
  land, land from the water. Right beside you (within a fifth of a step) the loudest; at the edge
  of reach about a third as loud.
- One quiet sound for what you are on: the sea at sea, land on land, a lake on a lake wide enough
  for the overlays switched on, all as loud to the ear.
- A few placed sounds of each kind, three unless you change it: of the rivers within reach the
  widest play, then the nearest, and so of the cities and towns, the lakes and the motorways. The
  sea heard from land and land heard from the water are one more each.
  A city or town is heard from where it lies, by its size: a town's traffic, a big city's horns
  and crowds from half a million people, a megacity's din from five million. A place whose
  population the map does not know sounds by its kind, a city as a town.
- A short sound when you cross a line that has no sound of its own: a country border, a border
  inside a country, the coast, a whole degree of latitude or longitude, and with Transport on a
  road. Once a step at most for each, under what lies near you, the coast the softest.

The overlays pick what sounds, as they pick what steps speak. Ctrl+1 switches Political on
or off, Ctrl+2 Water, Ctrl+3 Transport, Ctrl+4 Terrain; several can be on at once, and the app remembers
them. With none on, General applies. Water has lakes and rivers, as many as the step size lets
through. Without
Water, whatever else is on, only the great ones are heard and spoken, at every step size: rivers
at least 300 km long and lakes of at least 100 square km. General has the widest cities too,
spoken and heard. Political has the borders inside a country, for levels at least about a step
wide, and the towns, villages and districts, spoken and heard as the step size lets them through.
Transport has the motorways, trunk and main roads, and the railways, spoken, heard from their nearest point (a motorway
a little louder than a main road) and with a sound when a step crosses one long enough for the
step size. General names a
motorway only when nothing else it speaks is within the step, and plays no road sound. The sea,
the country border and the coast sound whatever is on. The overlays never change what a key you
ask with answers: the border keys, where am I, the number keys and the
scanner say the same whatever is switched on.

While you hold a key, the sounds slide between the steps instead of jumping, so a river you pass
swings round you. The way between two steps is checked: land or a country crossed and left again
within one step still sounds, at the moment you pass it.

- **Sound volume**: how loud all the map's sounds are, in percent. F2 and F3 change it too, and F4
  mutes.
- **Head**: the head the sounds are placed around, with headphones. Everyone's ears differ, and
  one head may make ahead and behind easier to tell apart for you than another. Built-in is Steam
  Audio's own; Head 1 to Head 9 are nine real people's heads, measured, chosen to differ from
  each other as much as possible. A head chosen is heard at once. The Test button beside it sends
  a sound slowly round you twice, saying front, right, behind and left as it passes each; choose
  another head while it plays to compare. Escape or the button again stops it.
- **Sounds heard within, in steps**: how far away a river or the sea is heard, counted in steps of
  the current size. At 2 and a 5-mile step, things within 10 miles are heard. Louder the nearer they
  are.
- **Sounds heard within at least**: however small the step, a river or the sea this near is
  heard, so a river can be followed by ear zoomed far in. 2 nautical miles (3.7 kilometres) by
  default: below 1-mile steps, sounds are heard within 2 miles.
- **Extra sound detail**: how many step sizes finer than speech the sounds listen. At 1 and a
  50-mile step, you hear the rivers speech would name at a 25-mile step. 0 hears only what speech
  would name.
- **Placed sounds of each kind at once**: how many things of one kind heard from a side play at
  the same time: so many rivers, so many cities and towns, so many lakes, so many motorways. When
  more of a kind are within reach, the widest play, then the nearest. 0 plays none.
- **Placed sound kept until another is wider by, percent**: a placed sound that is playing keeps
  its place until another within reach is this much wider, so the sounds do not swap back and forth
  as you move. 0 always plays the widest.
- **Rivers followed within, in steps**: on a river or this near it, you hear it where it runs on,
  about this far out: ahead and behind when you stand on it, and round a bend where it goes.
  Further off, it is one sound from its nearest point. Only the nearest river is heard both ways;
  any other this near is one sound from its nearest point. Below 1-mile steps it grows with the least
  reach. 0 always plays one sound at the nearest point. The river you are on always plays.
- **Land sound, percent**: how loud the quiet sound of the land you are on is. 0 makes land silent.
- **Lake sound, percent**: how loud the lake you are on is, all around you. By default as loud to
  the ear as the land. 0 makes it silent.
- **Sea sound, percent**: how loud the sea you are on is, all around you. By default as loud to
  the ear as the land. 0 makes it silent.
- **Height tone, percent**: how loud the tone of the Terrain overlay is, whose pitch is the height
  of the ground. 0 makes it silent.
- **Height clicks**: which ground the clicks of the Terrain overlay mark: higher ground, lower
  ground, both, or off. Shift+F and the Options menu change it too.
- **Rivers and lakes sound, percent**: how loud a river right beside you plays; also a lake from
  its shore, the sea heard from land and land heard from the water. Further off quieter, about a
  third as loud at the edge of reach; a much shorter river a little quieter. Everything near you
  together is never more than about twice this. A river nearly too short for the step fades out
  as you zoom out. 0 silences them.
- **Cities, towns and roads sound, percent**: how loud a city or town heard from where it lies,
  or a road with Transport on, plays right beside you, by default as a river; quieter further off,
  and a small town a little quieter than a big city as near. 0 silences them.
- **Crossing sounds, percent**: how loud the short sounds of lines crossed play: the coast, the
  borders, the degree lines and motorways. 0 silences them.
- **Sound updates per second while moving**: how often the sounds are placed anew between two
  steps, so they slide. 0 moves them once per step, in a jump.
- **Listening height, in steps**: how high above the map you hover, in steps of the current size.
  A river right beneath you is heard from straight below, one further off from lower ahead. 0 puts
  everything level with you.
- **Listening height grows per tenfold step, times**: from 1-mile steps up, you hover this many
  times higher, in steps, each time the step is ten times larger. At 2, one step high at 1-mile
  steps, two at 10 and four at 100, so zooming out sounds like rising: everything closes in beneath
  you and the sounds spread less to the sides. 1 keeps the same height in steps at every size.
- **Sounds behind, percent**: how loud a sound right behind you is against the same sound ahead.
  100 makes no difference.
- **Pitch behind, semitones down**: how much lower a sound right behind you plays, as an extra cue
  for behind. 0 makes no difference.

## Licences

The app is free software under the GPL-3.0. Map data © OpenStreetMap contributors, under the
ODbL; borders and coastlines from Natural Earth. Placeholder sounds by Kenney (CC0). The heads
of the Head setting are from the HUTUBS HRTF database (F. Brinkmann et al., TU Berlin, Huawei and
Sennheiser; CC BY 4.0).

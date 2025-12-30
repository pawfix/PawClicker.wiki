# Functions

---

- [main.js](#mainjs)
  - [Windows](#windows)
  - [State](#state)
- [clicker.js](#clickerjs)
  - [Stat control](#stat-control)
  - [Display](#display)
  - [Game mechanics](#game-mechanics)
- [shop.js](#shopjs)
  - [Shop utilities](#shop-utilities)
  - [Game mechanics](#game-mechanics-1)
- [btn.js](#btnjs)
  - [Opening windows](#opening-windows)
  - [Managing current windows](#managing-current-windows)
- [achivements.js](#achivementsjs)
  - [Stat progression](#stat-progression)
- [stats.js](#statsjs)
  - [Display / UI generation](#display--ui-generation)
- [ui.js](#uijs)
  - [UI state control](#ui-state-control)
  - [Input handling](#input-handling)

---

## main.js

[View raw file](https://raw.githubusercontent.com/pawfix/PawClicker/refs/heads/feature/achivements/src/main/main.js)

### FUNCTIONS FROM main.js ARE NOT CALLABLE FROM ANY WINDOW

---

### Windows

<br>

~~~javascript
createWindow()
~~~

Runs when the app is ready and creates the main window.

**Window options**
- width: 1200
- height: 800
- frame: false
- webPreferences:
  - preload: preload.js
  - nodeIntegration: true
  - contextIsolation: false
- Uses `index.html`

<br><br>

~~~javascript
createSettingsWindow()
~~~

Runs when IPC receives a request from the main window.

**Window options**
- width: 600 (minimum)
- height: 800 (minimum)
- resizable: true
- frame: false
- title: Settings
- modal: false
- webPreferences:
  - preload: preload.js
  - nodeIntegration: true
  - contextIsolation: false
- Locked aspect ratio: `2 / 1`
- Uses `settings.html`

<br><br>

---

### State

<br>

~~~javascript
loadStats()
~~~

Loads user data from the JSON save file.

**Returned data**
- `stats`
  - Default stats if missing or corrupt
  - `data.stats` otherwise
- `shop`
  - Default shop if missing or corrupt
  - `data.shop` otherwise

**Side effects**
- Sets `shop.clicks = stats.click`
- Sets `shop.power = stats.power`

<br><br>

~~~javascript
saveAll()
~~~

Saves all user data.

- Writes received stats and shop data to the JSON save file

<br><br>

---

## clicker.js

[View raw file](https://raw.githubusercontent.com/pawfix/PawClicker/refs/heads/feature/achivements/src/assets/clicker.js)

---

### Stat control

<br>

~~~javascript
requestUserStats()
~~~

Requests user stats from `main.js` using IPC.

<br><br>

~~~javascript
saveStats()
~~~

Sends updated stats to `main.js` using IPC.

- Replaces old stats
- Calls [`saveAll()`](#saveall)

<br><br>

---

### Display

<br>

~~~javascript
updateDisplay()
~~~

Updates the UI with current user data.

**HTML elements**
- `cash`
- `click`
- `power`

**Behavior**
- Cancels execution if data is missing
- Updates innerHTML:
  - `Cash: ${stats.value}$`
  - `Click Power: ${stats.click}`
  - `Power Multiplier: ${stats.power}`
- On `DOMContentLoaded`, automatically calls:
  - `requestUserStats()`
  - `updateDisplay()`

<br><br>

---

### Game mechanics

<br>

~~~javascript
executeClick()
~~~

Handles a user click action.

- Increases cash by `click × power`
- Calls:
  - [`saveStats()`](#savestats)
  - [`updateDisplay()`](#updatedisplay)

<br><br>

---

## shop.js

[View raw file](https://raw.githubusercontent.com/pawfix/PawClicker/refs/heads/feature/achivements/src/assets/shop.js)

---

### Shop utilities

<br>

~~~javascript
saveShop()
~~~

Sends shop data to `main.js` using IPC and logs it.

<br><br>

~~~javascript
logShop()
~~~

Logs current shop data to the console.

<br><br>

~~~javascript
getShopPrice(item)
~~~

Returns the price of a shop item.

**Allowed items**
- `'click'`
- `'power'`
- `'auto'`

**Prices**
- click: `10$ × clicks`
- power: `100$ × power`
- auto: `250$ × auto`
- invalid item: `0$`

<br><br>

---

### Game mechanics

<br>

~~~javascript
shopBuy(item)
~~~

Attempts to purchase a shop item.

- Calls `getShopPrice(item)`
- Logs invalid items
- Sends item and cost to `main.js` using IPC

<br><br>

~~~javascript
toggleAutoClicker()
~~~

Toggles the auto-clicker state via IPC.

<br><br>

---

## btn.js

[View raw file](https://raw.githubusercontent.com/pawfix/PawClicker/refs/heads/feature/achivements/src/main/btn.js)

---

### Opening windows

<br>

~~~javascript
openSecondWindow()
~~~

Requests `main.js` to open the settings window using IPC.

<br><br>

---

### Managing current windows

<br>

~~~javascript
closeCurrentWindow()
~~~

Closes the currently active window.

<br><br>

~~~javascript
minimizeWindow()
~~~

Minimizes the currently active window.

<br><br>

~~~javascript
maximizeWindow()
~~~

Maximizes the currently active window.

<br><br>

---

## achivements.js

[View raw file](https://raw.githubusercontent.com/pawfix/PawClicker/refs/heads/feature/UI/src/assets/achivements.js)

---

### Stat progression

<br>

~~~javascript
LogStatProgress()
~~~

Tracks stat-based progression.

- Reads current stats via IPC
- Updates `statProgress`
- Compares values against advancement thresholds
- Calls `saveStatProgress()`

<br><br>

~~~javascript
saveStatProgress()
~~~

Persists advancement progress.

- Sends `statProgress` to `main.js` using IPC

<br><br>

~~~javascript
logClick()
~~~

Tracks click-related advancement progress.

- Increments click counter
- Logs progress
- Calls `saveStatProgress()`

<br><br>

---

## stats.js

[View raw file](https://raw.githubusercontent.com/pawfix/PawClicker/refs/heads/feature/UI/src/assets/stats.js)

---

### Display / UI generation

<br>

This file does **not** expose named callable functions.

**Behavior**
- Listens for IPC event `getUserStats`
- Cancels execution if data is missing
- Dynamically generates an HTML table showing:
  - Cash
  - Click power
  - Power multiplier
  - Auto-clicker count
- Injects table into `stats.html`

**On DOMContentLoaded**
- Automatically requests user stats from `main.js`

<br><br>

---

## ui.js

[View raw file](https://raw.githubusercontent.com/pawfix/PawClicker/refs/heads/feature/UI/src/renderer/ui.js)

---

### UI state control

<br>

~~~javascript
right_panel()
~~~

Toggles the right-side UI panel.

**State**
- `0` → visible
- `1` → hidden

**Behavior**
- Hidden:
  - `.rightPanel` display set to `none`
  - Toggle button aligned right
- Visible:
  - `.rightPanel` display set to `flex`
  - Toggle button positioned at `40vw`

<br><br>

---

### Input handling

<br>

**Global `keydown` listener**

- **Tab**
  - Prevents default behavior
  - Calls `right_panel()`
  - Triggers once per key press
- **Space**
  - Prevents scrolling
  - Calls `executeClick()`

<br><br>

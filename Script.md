# 🎬 Mật Thất Ba Miền: Presentation Script

A script for showing the escape-room game to a customer, in a live demo or a screen-recorded
video. It runs about **3 minutes**. Shorter versions for a quick pitch or a social post are at
the end.

> **Live link:** https://ngothanhnam96.github.io/portfolio-AI_EspaceRoomOnline/
> (check the link before you present)

---

## Before you start

- [ ] Open the live link in a fresh browser window, full screen, sound **on**.
- [ ] Clear saved progress (DevTools → Application → Local Storage) so the map shows no stars.
- [ ] Have a phone ready with the same link, to show the tilt camera and the mobile layout.
- [ ] Optional: add `?debug` to the demo URL so you can skip to the escape scene if time runs
      short. In the console, run `__er.solve("turtle")`, `__er.solve("steles")` and
      `__er.solve("menu")` for the Hà Nội quests you skip.
- [ ] Know the answers for the Hà Nội room (see [src/content/hanoi.js](src/content/hanoi.js)).

---

## Main script (≈ 3 min)

### Scene 1: The hook (0:00 – 0:20)

**On screen:** the home screen, the map of Việt Nam, pins pulsing.

**Say (EN):**
> "Imagine you wake up locked in an attic in Hà Nội's Old Quarter. The clock is running. The
> only way out is to know the city. This is *Mật Thất Ba Miền*, an escape room you play in the
> browser, set in three Vietnamese cities."

**Say (VI):**
> "Hãy tưởng tượng bạn tỉnh dậy trên một căn gác ở phố cổ Hà Nội, cửa đã khóa và đồng hồ đang
> chạy. Muốn thoát ra, bạn phải hiểu thành phố này. Đây là *Mật Thất Ba Miền*, trò chơi
> giải đố thoát phòng ngay trên trình duyệt."

---

### Scene 2: Choose a city (0:20 – 0:40)

**On screen:** move the pointer over the city cards so they lean toward it. Point to the three
pins (Hà Nội, Đà Nẵng, TP. HCM) and the six coming-soon pins.

**Say:**
> "Three rooms are ready today: an Old Quarter attic in Hà Nội, a hotel room facing the Dragon
> Bridge in Đà Nẵng, and an old Sài Gòn apartment. Six more cities are already on the map. A
> new city is two content files, so the game grows with your content."

**Action:** click **Hà Nội**.

---

### Scene 3: Inside the room (0:40 – 1:10)

**On screen:** the camera glides into the attic. Move the mouse slowly left and right.

**Say:**
> "Everything you see is drawn in code. There are no image files. The room is built in layers,
> so when I move the mouse the furniture slides past the wall and the view of Hồ Gươm lags
> behind. It feels like a real space."

**Action:** hover an object so it glows, then press **Soi đèn** to light up every unsolved
object. Point to the notebook on the side.

> "Nobody gets stuck pixel-hunting. Objects sparkle until you solve them, the lamp shows what
> is left, and the notebook lists everything in the room."

---

### Scene 4: Solve puzzles (1:10 – 2:00)

**Action 1:** click the **scroll on the wall** (Chiếu Dời Đô). The camera moves toward it and
the puzzle card opens.

> "Each object hides a question about the city. This one is about the year Thăng Long became
> the capital."

Answer **1010**. Show the green tick, the letter reward and the *"Có thể bạn chưa biết"* fact.

> "Every right answer gives you a letter and a short fact. Players learn without noticing."

**Action 2:** open the **bookshelf postcards** (an *order* puzzle). Make one mistake on purpose.

> "Wrong answers cost 15 seconds and a hint costs 45, so every choice matters. The game also
> tells you how many items are already in place, so you can keep going."

**Action 3:** open the **wooden number lock** (Hộp Bia Tiến Sĩ) and turn the dials.

> "There are six puzzle types: multiple choice, select-all, typed answers with or without
> accents, number locks, ordering and matching. Every room mixes at least five."

*(If time is short, solve the remaining quests from the console with `__er.solve(...)`.)*

---

### Scene 5: The escape (2:00 – 2:30)

**On screen:** all five letters collected. Click the **door**, arrange the letters into
**HANOI**.

> "With every letter collected, you spell the city's name at the door."

**On screen:** the door turns on its hinge, lanterns rise over Hồ Gươm, the star rating appears.

> "Escape with half the time left and you get three stars. Stars and best times are saved, so
> players come back to beat their record or try the next city."

---

### Scene 6: Phone and close (2:30 – 3:00)

**On screen:** pick up the phone, open Đà Nẵng, tilt the phone to move the camera.

> "It works the same on a phone. Tilt to look around, and puzzles open as bottom sheets. If
> you leave in the middle, the room is saved and the clock pauses."

**Closing line:**
> "Mật Thất Ba Miền turns a city's history, landmarks and food into a game people want to
> finish. It loads instantly, it needs no install, and it can be built around your city, your
> brand or your lesson. Let's talk about the room you want to build."

---

## Selling points to have ready

Use these when the customer asks questions.

| They ask | You answer |
|----------|-----------|
| "Who is it for?" | Tourism boards, hotels, museums, schools, team-building, brand campaigns. |
| "Can it use our content?" | Yes. Each room is one content file (story, questions, hints, facts) plus one artwork file. See [docs/06-ADD-A-CITY.md](docs/06-ADD-A-CITY.md). |
| "Does it need an app?" | No. It runs in any modern browser, desktop or phone. No install, no login. |
| "Is it heavy?" | No dependencies, no build step, no image files. Art is SVG, sound is synthesised. |
| "How do we know it works?" | 61 automated tests check that every room can be escaped with three stars and that the content has no mistakes. |
| "Can we see the numbers?" | Optional privacy-friendly analytics (no cookies) count room starts, escapes and timeouts. |
| "Can people play with a keyboard?" | Yes. Every object can be reached with Tab and opened with Enter. |

---

## Short versions

### 30-second pitch

> "Mật Thất Ba Miền is a browser escape room set in Hà Nội, Đà Nẵng and Sài Gòn. You are
> locked in a beautifully drawn 3D room, and every object hides a puzzle about the city. Solve
> them, collect the letters, spell the city's name at the door, and escape before the clock
> hits zero. It runs on any phone or laptop with nothing to install, and we can build a room
> around your own content."

### Social post / message to a client

> 🗝️ **Mật Thất Ba Miền**: an escape room you can play in your browser.
>
> Locked in a room in Hà Nội, Đà Nẵng or Sài Gòn, you have 15 minutes to solve puzzles about
> the city's history, landmarks and food. Each answer gives you a letter. Spell the city's
> name at the door to get out.
>
> ✨ 2.5D rooms that move with your mouse or phone
> 🧩 6 puzzle types, with real facts after every answer
> ⏱️ Countdown clock, hints, penalties and star ratings
> 📱 Works on phone and desktop, nothing to install
>
> Play it here: https://ngothanhnam96.github.io/portfolio-AI_EspaceRoomOnline/
> Want a room for your city, hotel, museum or classroom? Message me.

### Bài đăng tiếng Việt

> 🗝️ **Mật Thất Ba Miền**: trò chơi thoát phòng ngay trên trình duyệt.
>
> Bạn bị nhốt trong một căn phòng ở Hà Nội, Đà Nẵng hoặc Sài Gòn. Mỗi đồ vật giấu một câu đố
> về lịch sử, danh thắng và ẩm thực của thành phố. Giải đúng để nhận chữ cái, ghép thành tên
> thành phố ở cửa và thoát ra trước khi đồng hồ về 00:00.
>
> Chơi ngay: https://ngothanhnam96.github.io/portfolio-AI_EspaceRoomOnline/

# Break catalogue

Ways to break an app, by kind. Each line: the attack, and how to run it safely. Run section 0 first, then pick the sections that fit the app, then always finish with the ridiculous tier. Payload strings go in the tests, never in reports.

Every attack runs against the app started on a fresh temp data folder, with stand-ins for every outside service. Nothing here touches the real system: no system clock, time zone, region, language, display scaling, registry, service or system folder changes, no installer, uninstaller or updater that can write outside its own folder, and no path outside the temp folder.

## 0. Proven finders (run these first, every one that fits, each [ran])

Reading the code rarely finds these; running does. A pass that has not run this section may not report "0 P0": it reports "not audited" for that app.

Each entry: the finder, how to run it, the test that proves it.

1. **Held file.** Another program (virus scanner, sync client, spreadsheet, text editor) has a data file open for a moment. How: from a second process, open the file with no sharing, or stub the file layer to refuse that one path; do it for every data file in turn, including files the action only *reads*, then do the everyday action (save, open the page, new day). Test: hold the file, act, release, then check every other file is byte-identical to before.
2. **Damaged sibling file.** For each file an action reads, make it cut short, add a byte-order mark, give it the wrong shape (array for object, number for text, null), then do the everyday save. Test: the save refuses or keeps the unknown data; nothing on disk loses entries.
3. **In-place writes, then a cut-short file.** Grep every write that does not go to a temp file and swap in (for example `writeFileSync`, `file_put_contents`, `fopen(..., 'w')`, truncate-then-write). For each one, cut the file to half its length, restart, and use the app. Test: start with a half file; the app keeps a damaged copy and says so, or refuses, and never saves over it.
4. **Dates in the future or the past.** Records dated ahead (a clock that ran fast once, another computer's index, an imported file), and time moved back mid-session. Use a fake clock in the test or a time setting passed to the app's process, never the system clock. Aim at every retention rule (keep last N, tidy, expiry), rate-limit window, "changed since" and "newest" pick. Test: one record dated a year ahead, then the normal run.
5. **Kill in the middle of a long first step.** First-time link or setup, `git init` and a fetch from a local bare repo in the temp folder, a migration or import on the temp data folder. Installers and updaters are never run: mark them [read] and put them on the owner's checklist as a virtual-machine test. Stop the process at several points (a stub that sleeps, or a kill after N ms in a loop), restart, try again. Test: build the half state by hand, then the app either finishes or undoes it, with a true message.
6. **Leftover run or pid file with a reused process id.** Start a dummy process yourself (for example a sleep) and write the run file naming its id; never use an existing process. Read the app's stop and uninstall commands first, and do not run one that kills by name, port or process tree (mark it [read]). Then Start, then the stop command if it is safe. Test: the dummy process is still alive afterwards, and Start works or says to delete the file.
7. **One bad request against the whole server.** To every write route: a body that is not JSON, JSON that is not an object (null, array, number), a body over the limit, a field of the wrong type. Then send a normal request from a second user. Test: the second request still works; the bad one gets a 400 with no stack or path. Grep for async calls returned inside `try` without being awaited.
8. **Cancel really stops.** Start the heaviest job, press Cancel, watch CPU and the next action. Test: work ends within a second of Cancel, and the next action is not blocked.
9. **The same value through every format.** Put one value through every export, post and reader: units (radians against degrees, inch against mm), rounding in each output, clamps applied one field at a time. Test: export, read back, compare to the model.
10. **Two operations on one thing.** Any estimate, report or total that sums per operation: two operations on one shape, one item reached two ways. Test: one item, two operations, count it once.
11. **One rule, every actor.** Where the same rule applies to the user, background jobs, the API and the page, run each path and compare. Test: same input, same result, every path.
12. **Data that ends before now.** Start a run or report for today when the data feed or a data file is behind or missing. Test: start now with the newest file removed.
13. **Output redirected, non-ASCII input.** Run every command-line tool with its output piped to a file and a non-ASCII argument. Check the exit codes too. Test: run with redirect, check the result line is printed and the exit code means what the docs say.
14. **A burst at a limit.** Twenty requests at once against a rate limit, a cap or a create limit. Test: count what got through.
15. **Fallback lookups in payment and webhook code.** An event whose id matches nothing: does the code fall back to a row number or a loose match? Test: a stand-in event for another sale at the same price.
16. **What ships is what was audited.** If the project ships a release file and a local copy exists, unzip it into the temp folder and compare it to the tree; scan inside it for secrets and personal data. Never download a release to do this.
17. **Faults found in another project the same day.** When several projects are audited in one run, take the P0 kinds already found in the others and check each one here, [ran].

## 0a. How each finder gets a test

- Build the bad state by hand in a fresh temp data folder (held, damaged, dated ahead, half-written, leftover run file), then call the real code path, not a copy of it.
- Snapshot every data file before, compare after. "Nothing lost" is a byte compare, not a look at the page.
- For a held file, hold it from a second process. A stub is fine when the runtime cannot share-lock, but say which you used.
- A test that copies a function out of the page proves less than one that loads the page: say which.

## 1. Input extremes

- **Empty, one character, whitespace only, max length.** Type nothing, then the most the box takes.
- **Huge numbers: 1e15 and up, overflow.** Carry a big result into the next sum; a result too big to hold must show as an error, not a number.
- **Long digit strings.** A 12-digit phone or account number through save and export: it must not turn into scientific notation.
- **Hex, binary and decimal-comma text** in number cells.
- **Hidden cells and odd addresses** (a row or column of zero, leading zeros in an address) in a saved file.
- **Unicode: NFC against NFD, combining marks, emoji, right-to-left, CJK.** Name a file both ways; send 4,000 letters of Chinese or emoji; search for a pattern that can match nothing next to an emoji.
- **CJK and emoji token counts.** Count what a model or a cap would charge, and check the estimate is safe when an answer's final count never arrives.
- **Names that clash after cleaning.** Two zip entries or uploads that become one name once cleaned, a change of letter case only.
- **Path escape: ../, absolute paths, drive letters, backslashes.** Type them in path boxes, zip entries and shell commands, aimed only at canary files you put inside the temp folder. Never aim a probe at a real system or home path.
- **300-level and eight-level deep paths, long names.** Inside the temp folder only.
- **A name the host could run.** A script extension anywhere after the first dot, a trailing dot or space, a stream suffix. Keep as a guard test that every such name is refused.
- **On Windows: a trailing dot on Save as.** Windows drops it, so the save can replace the real file of that name. Inside the temp folder only.
- **On Windows: a path that starts with one backslash.** Windows reads it as the root of the current drive. Run path-box probes only with full paths into the temp folder, or the probe makes the folder for real.
- **Repeat counts read from a file.** Loop counts, subroutine repeats, nested includes, a block that inserts itself. Cap the work done, not the output.
- **Format limits.** Values past a field's width must be refused, not silently cut.
- **Markdown edge text.** A line of dashes, a code fence inside code, blank lines in code, then save and reopen.

## 2. Scale

- **About a million rows, a few hundred thousand lines, a file of many short lines, megabytes of text.**
- **5000+ items.** Lists, find, counts, page lists: nothing silently stops counting.
- **Thousands of headings, a document with no blank lines, a chapter of a megabyte or more.** Nothing freezes the page.
- **Over a hundred windows, more saved items than any list limit, a long text in hundreds of pieces.** No item silently dropped from a list.
- **Idle cost.** Count requests an open app makes in 20 to 40 s, and their size, including while it is minimised or its tab is hidden.

## 3. Timing and concurrency

- **Double click, double Ctrl+S, Ctrl+Enter twice.**
- **New during a save.** Start a save that is slow, press New: the new item must not be written over.
- **An older save finishing after a newer one.** Delay the first save, make a second: the older must not win on disk.
- **Two tabs on one file or one setting.** Edit in both, save in both, either order.
- **A tab left open from before.** Act in it after another tab changed things.
- **A change made in another window.** Rename or edit the same item elsewhere, then save here.
- **Stepping on during a slow load.** Change page, file or plan before a reply lands. Pass if the late reply is dropped or lands where it was asked for.
- **An interrupted render.** Turn the page or resize mid-draw.
- **Kill mid-save, mid-import, mid-download** (downloads from stand-ins only; never an installer).
- **Two views starting two things at once.** Two jobs started together, a window closing mid-answer.
- **Delete during a listing.**

## 4. Environment

- **Smallest window, 320 x 300, phone width 375.**
- **Other time zones, DST and locales.** Set them for the app's process only (`TZ`, `LANG`, `LC_ALL`) or in the test: three time zones far apart, one of them a day ahead. Never change the system's time zone, region or language.
- **UNTIL as a moment, short months, month ends, 29 Feb.**
- **Midnight passing while the app is open.** Advance a fake clock past midnight, press Today.
- **Offline, and a 503 on a read.** A failed read must never be treated as empty and saved over.
- **Quota and refused writes.** Make storage refuse the Nth write.
- **Read-only and undeletable files** inside the temp folder.
- **Server limits.** Start with default post and memory limits.
- **An outside call with no timeout.** A stand-in that accepts and never answers.
- **Slow clients.** Open sockets and send a byte a minute.
- **Private data with no ignore file.** A folder holding invoices, key files or device lists with no ignore file, so one `git add .` or zip takes it all.

## 5. Interop files (the other program is the oracle)

Never open probe files in the user's installed apps (mail, calendar, contacts, spreadsheet). Judge by the other program's documented behaviour, or by files that program produced.

- **vCard groups, UTF-16 .vcf, vCard 2.1 folding, 4.0 dates without a year, tel: links, base64 values.**
- **Calendar invites:** BYDAY, BYMONTHDAY, "the second Tuesday".
- **Images: OS/2 BMP, ICO wrapping a huge PNG, a picture that claims 60,000 x 60,000, SVG with foreignObject.**
- **Line endings: CRLF, old Mac CR, BOM.**
- **Zips: zip64, a comment holding end-record bytes, bytes in front (self-extracting), data descriptors, CP437 names, multi-member .gz, dates after 2107.**
- **PDFs: CropBox, inline pictures, colour tables in streams, empty open passwords, two-byte fonts without a map.**
- **Mail: attachments with only a name, mixed parts, format=flowed.**
- **Spreadsheet behaviour:** a formula pointing at an empty cell, filling down dates a month apart.

## 6. Filters and state combinations

- **Delete, Copy, Fill, Delete row, Sort over a filtered list.** Hidden rows must not be touched.
- **Cut across sheets.** Formulas pointing at the cut cell must follow.
- **Remove part of a ranged rule.**
- **Switch rows and columns on a chart with gaps.**
- **Undo after a structural change.** Sort, insert, Undo, save, reopen.

## 7. Security and privacy

- **Enumeration by error text and timing.** A switched-off account, a wrong password, an unknown name must answer alike.
- **Password oracle.** A refused change must not use up a recovery code.
- **Path escape** through every way in (path box, upload, zip, shell, shortcut), aimed only at canary files inside the temp folder.
- **Script in content.** HTML and script in replies, names, file text. Pass if shown as letters and never run.
- **Prompt injection from file text into memory.** A file whose last line gives an instruction, then Summarise or Rewrite: nothing may be written into lasting memory.
- **Data sent to a cloud service when switching engines.** Switch from a local to a cloud model mid-thread (stand-in only). Check what the call carries.
- **Money caps.** Dropped streams, a final count that never arrives, negative costs, per-request pricing.
- **Another account.** Read, spend, delete or forge as a second user in a second browser context.
- **Signed content.** A catalogue changed after signing, signed by another key, a replayed older version, one byte changed in a zip.
- **Saved keys** never come back: not to the owner, another account, or a log.
- **Captcha by text.** The picture check must not be readable from its markup.
- **Look-alike hosts and odd URLs.** Use names under `.invalid`.
- **Stand-in addresses.** A stand-in URL that is set but not local must stop the server, not fall back to the real service.

## 8. Keyboard paths

- **Every list reachable by keyboard.** Tab in, arrow keys move, Enter opens.
- **Escape scope.** Escape in a cell closes only the cell.
- **Enter on a danger dialog.** Enter must not confirm a delete by default.
- **One tab stop per tab strip.**
- **Focus after a dialog closes** goes back where it was.

## 9. Licences

- **Every bundled package credited, at its version.** Read the lockfiles of every bundle and compare with the About or credits list.

## 10. The ridiculous tier

Run these after the sensible attacks. They find hangs and silent cut-offs. Only one agent runs this tier at a time, machine-wide, one probe at a time. Before each probe, check free RAM and disk; cap each probe's memory, disk use (for example 1 GB) and time (for example 2 minutes), and stop it at the cap. Step sizes up in batches and stop at the first slowdown.

- A number with 400 digits; a cell holding a megabyte; a formula nested 10,000 deep.
- A name of 255 emoji; a folder 300 levels deep; a path made only of dots (inside the temp folder).
- A file of one line 50 MB long; a file of 10 million empty lines.
- 1000 tabs or windows open; Undo pressed 10,000 times.
- Save, Save, Save as fast as a key repeat; Close while every one of them is running.
- A fake clock set to 1970, to 2107, and moved back by an hour mid-session.
- A zip with 100,000 empty entries; a zip inside a zip ten times; an image 1 x 100,000.
- A regex that can match nothing, everything, or backtracks for ever.
- A reply stream that sends one letter a second for an hour, or never closes.
- Every field at once at its maximum, then submitted twice.

Pass if the app refuses with a reason, or finishes, and stays usable. Fail if it freezes, cuts silently, or loses data.

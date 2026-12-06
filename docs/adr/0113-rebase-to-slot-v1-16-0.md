# 0113. Rebase the patch set onto slot v1.16.0

- Status: Accepted. Amends [0112](0112-rebase-to-slot-v1-15-2.md) when accepted
- Date: 2026-12-05
- Deciders: maintainer (Felipe Paiva)
- Related: [REBASE.md](../REBASE.md), [ADR 0110](0110-rebase-to-slot-v1-14-0.md), [ADR 0112](0112-rebase-to-slot-v1-15-2.md), `SLOT_PIN`, patch 0167

## Context

Upstream tagged v1.15.3 and v1.16.0 (commit 8fbc608, tarball sha256 a3b25086...14bf): 49 commits and 300 files past
v1.15.2. `MGBA_COMMIT`, `GPSP_COMMIT` and `GAMBATTE_COMMIT` did not move; only the DS core recipe changed, so no host
core rebuilds and the `gpsp_*` and `gambatte_*` pins stay. The dry run stops at patch 0002, so this is a heavy rebase.
Upstream no longer accepts pull requests, so nothing here is offered back.

One upstream commit (`42694765`, "Format the workspace with rustfmt") reformats 166 files, which would make most of our
patches conflict on whitespace alone. It is exactly `cargo fmt --all` of its parent (checked: formatting `03b1de99`
gives the same tree), so the move was done in three steps:

1. Cherry-pick the 166 patches (the old `rustfmt-1-15-2` patch is dropped) onto `03b1de99`, the commit before the format.
2. Carry each commit across the format commit mechanically: the tree is upstream's formatted tree plus our changed
   files, each run through rustfmt. Upstream test files are never reflowed (their named exceptions are single lines,
   see `check-upstream-tests.sh`): our edit is merged into upstream's formatted file. A few files of ours do not parse
   in the middle of the series (the glued names ADR 0110 lists, repaired by patch 0157); they stay unformatted until then.
3. Cherry-pick the result onto v1.16.0 and add one adaptation patch (0167, `adapt-to-1-16-0`).

Every one of our patches is now rustfmt clean on its own, so the series needs no rustfmt patch at the end.

| Upstream | What it touches in ours | What we did |
|---|---|---|
| 1.15.3 Auto Load State split into Resume on Insert and Resume on Power On; eject always saves | our save on eject tests turned `eject_save` off so a hand written `.sav` loads on the next insert; `scripts/device-controls.sh` and `scripts/auto-play.sh` wrote `eject_save=0` | followed upstream. The two tests turn Resume on Insert off instead (`nes_eject_save.rs`, `wswan_saves.rs`); the device scripts no longer write the key, the per game states they put back around each run keep the card's own states untouched. Our `shader_nes` and `shader_snes` lines stay the last two of `slot.state` |
| 1.16.0 Turbo Buttons setting removed (clear Turbo A and B in Controls) | the emulator's `turbo` flag fed our `TurboMode` (pass through, turbo, off); Turbo A/B rows were hidden when the setting was off or the shelf passes X and Y through; the console Controls rows (ADR 0108) hid their Turbo rows when the setting was off; each system's own controls file (ADR 0108) can bind Turbo A and B over the shared ones; `snes_emu_input.rs` and `nes_quick_menu.rs` toggled the setting | followed upstream. The worker hands upstream's `mask_for` `pass_through || takes_xy` (the WonderSwan turned pad still asks for turbo), Turbo A/B rows are hidden only on pass through shelves (`xy_to_game`), console Turbo rows are always listed, the tests that flipped the setting now check turbo with no setting (the Turbo row test is gone with the row). Upstream's one-time migration of a card with the switch off (`turbo_off_moves_to_controls`) also unbinds Turbo A and B in every system's own controls file that exists (`unbind_console_turbo`), or turbo would come back on those systems; `console_controls.rs` tests it (upstream's `bindings.rs` stays untouched). `TurboMode` stays for its own tests; its `Off` arm has no caller in the worker any more |
| 1.16.0 Frame Blending on the GPU under every core (`Ghost`, two game textures) | our variable game canvas (patch 0004 `canvas`) remade one SRC_W x SRC_H texture at the core's size | merged: `set_canvas` remakes both game textures, `upload` checks the canvas size before it turns the ring, and `Ghost::resize` remakes the blend buffers at the canvas size, so an SNES or PlayStation frame is blended at its own resolution, not squeezed to 240x160. A canvas change cuts the blend. In the move itself the added shelves still blend Off (`blending_for`, as in ADR 0110); patch 0168 then gives each its own Frame Blending row (below) |
| 1.16.0 handwritten titles on carts with no label art (`writes_by_hand`, `hand_reveal`) | the added shelves draw their own shells and title cards (`retro_face`); `writes_by_hand` would have said yes for them and Cart Studio would have animated Game Boy geometry over them | handwriting stays on the Game Boy family shapes: both functions answer no for a cart with a `retro_shell_of` shell. An added shelf cart that wears a Game Boy outline is written on like upstream's. `Cart` gained `tags`: our Cart literals and the PlayStation disc set (which takes its first disc's tags) carry it |
| 1.15.3 Wallpaper Shelf renamed Per Shelf, `Default.png`, collections | the per shelf file is found by the rack key, which covers our shelves | no change |
| 1.15.3 Battery Display and the settings regroup (General, System) | our CPU and Shelf Order rows sat on General before Lid Power Off | Lid Power Off follows upstream to System; CPU and Shelf Order stay on General after Game Titles, before Kid Mode. The upstream label test's named exception now places them before Kid Mode |
| 1.15.3 tests walk menu rows by name, render without the wallpaper; the main menu opens General, Game, Controls, Screen; battery and clock sit in the top corners of the shelf menus | upstream's `render_canvas_fill.rs` no longer pins a row's height, `durability.rs` compiles again (`..SlotState::default()`); the settings-long-list frames still differ because our General page has the Shelf Order and CPU rows; our render tests pressed Down once to reach Screen and counted ink from the top of the frame | the render_canvas_fill, gpsp and durability eight field exceptions are gone from `check-upstream-tests.sh` (those files are upstream's again, apart from durability's pce and two shader lines); the layout_golden exception stays, with v1.16.0's two settings-long-list hashes mapped to ours (e8040a94..., 12c67ec0...); `check-lint.sh` no longer patches upstream's durability literal. Our render tests walk to Screen by name and count ink from the menu window down (`QUICK_EDGE`); `select_x_gba.rs`'s state is re-derived from the unpatched v1.16.0 tree plus our two shader lines |
| 1.16.0 Kid Mode link play invites (`invite.rs`) | its core and platform byte matches are exhaustive | our cores and shelves answer 0, like the DS: they have no link cable, so an invite never names them |
| 1.16.0 overlay docs, USB-C audio, gallery thumbnail requeue | the audio device open path (our `wake_device` before a cart opens, patch 0018) | checked, no change; DS stays behind `feature = "nds"` |

## Decision

1. **Follow upstream** for the Auto Load split, the Turbo Buttons removal, GPU frame blending, handwritten titles,
   Per Shelf wallpapers and the settings regroup; ours adapts to them as the table says.
2. **The rustfmt commit is crossed mechanically**, not by hand, and the series carries no rustfmt patch.
3. **Frame Blending reaches the added shelves**, as a separate final patch (0168) after the move, decided by the
   maintainer on 2026-12-05 (below).
4. **CPU and Shelf Order stay on the General page.**

## Consequences

- One adaptation patch (0167) holds the compile and test fixes: the `tags` field, `invite.rs` arms, the removed turbo flag
  in `console_controls.rs` and our tests, `QuickRow::ALL` (a clean merge kept upstream's count where both sides had
  changed it to the same number, so the count was two short), the eject tests, the handwriting guard, the render tests
  and `select_x_gba.rs` above, the CPU row test (just above Kid Mode now).
- The both direction audit (every upstream v1.16.0 line present in the result, every line our old series added present
  in the result, whitespace ignored) lists only the lines this ADR changes on purpose.
- `cargo check --features nds` fails in `slot-store` on our exhaustive matches without DS arms; that was so on v1.15.2
  too and is unchanged.
- The buildbot nightly Gambatte host dylib (macOS arm64, host tests only, never shipped) changed while this move was
  open, so `gambatte_host_sha256_arm64` in `SLOT_PIN` was refreshed to its new hash, as `docs/SUPPLY-CHAIN.md` asks.
  The Gambatte and Game Boy host tests give the same results on the new dylib as on the old one.

## Frame Blending on the added shelves (patch 0168)

Before slot 1.16, Frame Blending was a core option on mGBA, gpSP and Gambatte and none of our cores had one, so ADR
0110 left the row off the added shelves. Since 1.16 the blend runs on the GPU after any core, and the move above makes
its buffers follow our canvas, so the row now works on every shelf. The maintainer chose to offer it now, as its own
patch after the move:

- **Rows.** Every added shelf's Screen page gains a Frame Blending row (Off, Mix, Ghosting), last on the page so the
  rows above keep their places, like the Scale rows of patch 0162 (ADR 0110). In a game, upstream's in-game Frame
  Blending row (Screen) steps the playing shelf's own value.
- **Storage.** Each shelf keeps its own value in `Config/retro_blending.txt`, one `FOLDER = blending` line each, not
  in `slot.state`, so upstream's state file and its byte for byte tests stay as they are. A shelf with no line, or a
  line that does not parse, blends Off; Game Boy family lines are ignored (their values stay in `slot.state`).
- **Default Off**, so nothing changes until a player picks it.
- **Choices.** `Blending::choices` now offers Off, Mix and Ghosting on our cores too (it offered none, and a step on an
  empty list would have panicked). Ghosting uses upstream's Game Boy Advance LCD response for the added shelves.
- **Test.** `slot/tests/retro_blending.rs` walks every added shelf's row through Off, Mix and Ghosting, checks that
  only that shelf moves, and that each value survives a reboot through the file.

## PS1 Crop (patch 0169)

Many PlayStation games draw inside a black frame of their own (Castlevania: Symphony of the Night has bars at the
top and bottom), so Stretch still shows the bars. The PS1 core has no fixed overscan to cut like the NES or SNES, so
the PlayStation Picture row gains a Crop that cuts the bars the game itself draws:

- **Choices.** PlayStation offers Crop, Stretch and Actual. Actual stays the default. PS1 still has no fixed
  overscan, so Stretch and Actual draw as before, and the other shelves' choices do not change.
- **Detection.** Every 30th frame the core runs, the filled 640x480 canvas is scanned for the box of pixels with any
  channel above 16. The box only grows (a union), so a dark scene or a black frame cannot zoom the picture in. The scan
  counts frames run, not frames drawn, because a still picture is sent once and then only repeated. A black frame is
  the worst case, about 0.25 ms on the host, once every 30 frames.
- **Starting over.** The box starts empty with each game and is cleared by an in-game Reset, a state that loaded and a
  disc that really changed. A refused state or a disc change with nothing to swap keeps it. When it is cleared, the
  published box is cleared at once too, so a paused game does not keep the old crop until its next frame.
- **Drawing.** Crop uses Stretch's layout over the content box, never cutting more than a quarter of the canvas on a
  side. Until a frame has shown content, Crop draws exactly like Stretch.
- **L1 and SELECT+Y.** SELECT+Y (Picture next) steps through Crop like the Picture row. L1 keeps its old walk
  (Actual to Stretch) because it only offers Crop on the shelves with a fixed overscan.
- **Storage.** `ps1 = crop` in `Config/picture.txt`, or `crop` for one disc in `Config/video_mode.txt`, the same
  files and words as the other shelves. Old values read the same.
- **Tests.** `slot/tests/ps1_crop.rs` (choices, a synthetic frame with a 48 px top and 32 px bottom border, the
  dark frame and the reset, the quarter clamp, the files, and on a running emulator: Reset, a loaded and a refused
  state, another disc and a one-disc game) and a real pcsx_rearmed run in `slot/tests/ps1_canvas.rs`.

## SuperGrafx 6-button picture key (patch 0170)

A gap from before this move, found by a sweep of the controls on the device. With the 6-button pad (`pad = 6` in
`Config/sgx.txt`), L1 and R1 go to the game, and SELECT+Y, the key the README promises for the picture, did nothing.
Patch 0134 put the picture on SELECT+X. The v1.9.0 move gave SELECT+X to Screenshot and Picture Next to SELECT+Y,
and that chord stayed on for the 6-button pad, but its handler asked `VideoMode::flipped`, which leaves the
SuperGrafx picture alone. With the 6-button pad seated, SELECT+Y now steps the picture the way the Picture row does
(Crop, Stretch, Actual, 4:3) and keeps it for the cart like L1 does. The 2-button pad is unchanged (L1 and R1 walk
the picture, SELECT+Y does nothing), and so is every other system. The choice is made at each start, so a
TurboGrafx-16 game after a 6-button SuperGrafx game has no SELECT+Y picture key. Tests: `slot/tests/sgx_platform.rs`
and `slot/tests/sgx_then_gba.rs`.

## Lessons

- A release that reformats the whole workspace can be crossed with no conflicts: check the format commit is pure
  `cargo fmt` of its parent, cherry-pick onto the parent, then rebuild each commit as the formatted tree plus our files
  through rustfmt (upstream test files merged, never reflowed).
- A clean merge is not a correct merge for counts: two sides that change `ALL: [QuickRow; N]` to the same N merge
  silently. Count array lengths after every heavy rebase (`cargo check --all-targets` finds them).
- When upstream moves a function, a conflict at its old place hides that our edit must move with it (`may_rewind`);
  the audit's missing added lines found none left after the fix.
- A test that walks the menu with one Down press per row breaks when upstream reorders a page; walk by name
  (`QuickRow::position`), as upstream's own tests do since 1.15.3. The harness had the same walk:
  `frame_dump.rs` pressed Down once from General to reach Screen, which since 1.15.3 opens the Game page, so its H1
  leg never found the shader row and gave up waiting for the insert in both trees. It now counts the rows to
  Screen with `QuickRow::Screen.position(&hidden_rows())`, which both trees have. The three-row walk moves the rest of
  the script by 20 frames, which put the `start` mark (10 frames after Start) on an edge of the test ROM's blinking
  text: one frame of emulator jitter flipped that composite frame in both trees (4 of 9 idle runs, upstream too). The
  mark now waits 30 frames (12 of 12 runs the same).
- The harness locks the emulator on the first update that finds the game playing, and calls the run late when that
  update leaves the lock more than 24.5 ms old. In that same update upstream's `record_cart` writes the card twice,
  each write fsynced: `slot.state` plus `recents.txt` for the new Recents entry (about 16 ms on this Mac), then
  `slot.state` again for the seated cart (about 8 ms). On bare v1.16.0 that update measured 22 to 28 ms in the B1 leg
  (and about 20 to 24 ms in H1, the patched tree alike), right at the budget, so B1 used up its retries. The harness
  card now starts with `Config/recents.txt` holding the GBA cart its legs insert, so the Recents write is already
  done and the update measured 7.6 to 8.6 ms. Recents are hidden on that card (`show_recents=0`), so no frame
  changes, and both trees still run the same update.
- The pixel tests return early, and pass, when no GL surface opens: a `task test` run from a shell with no window
  session passed `render_layout_golden.rs` on upstream's hashes. Prove a golden change with
  `SCRATCH_PNG_DIR=<dir> cargo test -p slot --test render_layout_golden` and check the PNG files were written.

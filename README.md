# Leatrix Plus for WoW 7.3.5 — fixed quest automation

Leatrix Plus (Legion, client 7.3.5, ruRU) with fixed "Automate quests" and
"Automate gossip". Original addon by Leatrix; this build only changes the
quest and gossip automation code.

## Fixes

1. **No more gossip spam.** On an NPC with one dialog option the addon selected
   the option on every `GOSSIP_SHOW`, including the same menu again, which made
   an endless loop. Now the same NPC and the same option count are not handled
   again for 2 seconds. The gossip is also left alone while a quest window is open.
2. **No more quest window spam and freezes.** The old code selected all available
   quests at once on `GOSSIP_SHOW` / `QUEST_GREETING`. When the server refused a
   quest (not acceptable, already taken), the window opened again and again.
   Now:
   - one quest is selected at a time; the next one is selected when the dialog returns;
   - the same quest is not selected, accepted or turned in again within 3 seconds
     (key = NPC ID + quest ID);
   - no new selection is made while a quest window is open.
3. **No stuck windows after turn-in.** Removed `HideUIPanel(QuestFrame)` after
   `AcceptQuest()`, so the client closes the frame itself. If the server refuses
   the quest (`AcceptQuest()` returns false), the frame is closed with `CloseQuest()`.
4. **Popup quests from the objective tracker.** The ticker called
   `ShowQuestComplete` 20 times in 5 seconds. Now it makes one attempt, cancels
   the ticker at once, and calls only with a valid quest log index.

## Install

Copy the `Leatrix_Plus` folder to:

```
<WoW>\Interface\AddOns\Leatrix_Plus
```

Replace the old folder. Restart the client or type `/reload`.

## Notes

- Hold **Shift** while talking to an NPC to turn automation off for that dialog.
- The NPC block list is still in the code (`isNpcBlocked`). Add an NPC ID there
  if automation causes a problem with that NPC.
- Not tested in game by the author of this build: the code passes a Lua 5.1
  syntax check only.

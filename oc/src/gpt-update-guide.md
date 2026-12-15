# Update Guide for GPT

Use this guide to help the maintainer update the wardrobe and related guides. The original release checklist is in [readme.md](readme.md).

## Stop for user review after every step

Complete one numbered step at a time. At the end of each step, show the user the result, any issues that need a decision, and any PR links. Stop and wait for the user to explicitly confirm that you can continue to the next numbered step.

The maintainer normally reviews `git diff` locally and pushes directly. In this workflow, use pull requests (PRs) for review from a phone. Keep one open data-update PR per repository and add commits to it as the update progresses. The maintainer normally merges these PRs after Step 9. Step 11 publishes the guide site separately.

Check script logs and reports before handing a step back. If GitHub access is read-only, report the blocker and provide a diff or patch for each affected repository. Share the generated files and review reports relevant to the step.

## Step 1. Confirm what kind of update this is

Confirm whether this is a game-version update or an item and suit addition under the current version. Record the update type and the exact wardrobe version tag to use in the CSV filename. Carry forward any details the user has already confirmed.

For a game-version update, confirm whether any story or guild-stage data needs to be updated, then follow the numbered steps in order. Include Step 5 when those changes are in scope.

For a same-version addition, complete the preparation in Steps 1 through 3, then run Step 6 (`make_wardrobe1`), Step 7 (`make_wardrobe` only), Step 9 (`top_ajglz_modules` only), and Step 10 (`full_top_ajglz`). Steps 4, 5, 8, and 11 are for game-version updates.

## Step 2. Draft the wardrobe CSV and get the user's approval

Review the user's list and the supplied event information. Confirm each entry's exact in-game name, whether it is a suit or an individual item, its acquisition source, and its short source. Ask about missing or conflicting values. Preserve intentionally blank fields when the user confirms them.

Prepare a draft named `V<version>.csv` using the confirmed wardrobe version tag. Stage the approved file in `dev-site/oc/input/` in Step 3. For example, when patch `13.5.1` is folded into the `13.5.0` wardrobe update, put those rows in `V13.5.0.csv`. Save it as UTF-8 with no header and four fields per row. Use the field order shown below.

```csv
0,ITEM_NAME,ACQUISITION_SOURCE,SHORT_SOURCE
1,SUIT_NAME,ACQUISITION_SOURCE,SHORT_SOURCE
```

Use `0` for an individual item and `1` for a suit. Show the user the exact filename and CSV contents so they can check the names, sources, and short sources. Apply any corrections and wait for the user to approve the draft before starting Step 3.

## Step 3. Collect and prepare the source files

Start each update in a fresh working directory. Check out the current `gh-pages` branches of `reanrean/dev-site` and `reanrean/nikkis_choice` side by side, keeping the directory names `dev-site` and `nikkis_choice`.

Use the source files supplied for this update. Prepare the workbook and the Lua data relevant to the approved wardrobe list. Collect the companion guild F-list CSV for a game-version update. Ask for any missing required files. Place the source files in `oc/src/` and the approved wardrobe CSV in `oc/input/`. Git ignores the release inputs in these directories, so record the files staged for the update.

| Input | Location and example filename | Purpose |
| --- | --- | --- |
| Data conversion workbook (`.xlsm`) | `dev-site/oc/src/1351-data-conversion.xlsm` | Supply the original workbook and preserve its worksheet names. The scripts read the clothing data, parameters, story stage attributes, and guild stage attributes directly. |
| Guild F-list CSV paired with the workbook (game-version updates only) | `dev-site/oc/src/1351-companion_guild_task_f_data.csv` | `make_f.js` reads this CSV. Use the companion file supplied by the team. The archive's `guild_task_f_data.lua_de` is a separate input format. |
| Static Lua data archive from the team | `1350lua.zip`, extracted to `dev-site/oc/src/1350lua/` | The wardrobe and acquisition data scripts read `.lua_de` files from this directory. Preserve the original file names and extensions. |
| Wardrobe CSV approved in Step 2 | `dev-site/oc/input/V13.5.0.csv` | `make_wardrobe1.js` reads every `.csv` in `input/` and takes the wardrobe version from each filename without its extension. |

- The team normally folds small patches into the base wardrobe release. Source files retain their own version numbers. A `1351` workbook and companion CSV can be used with `1350lua/` while the wardrobe entries are all labeled `V13.5.0` through `input/V13.5.0.csv`. This is an expected combination. Keep the filenames supplied by the team and the actual version of the Lua directory. The workbook and companion CSV examples above use English labels for readability.
- Combine batches that share a wardrobe version in that version's CSV. Keep a separate CSV for each distinct wardrobe version being updated. For a single-version update, keep earlier versions' CSVs outside the working copy's `input/` directory.
- The scripts accept different version prefixes and allow multiple candidates in `src/`. In practice, keep one `.xlsm` workbook, one extracted Lua directory, and one companion `.csv` when running `make_f.js`. The workbook readers select by descending filename order, and `make_f.js` does the same for the companion CSV. The Lua readers take the first directory directly under `src/` whose name contains `lua`. Keep older files, Excel lock files beginning with `~$`, and unrelated CSVs outside the directories the scripts scan.

### Extract the Lua archive

The common archive name is `<version-without-dots>lua.zip`, for example `1350lua.zip`. This archive already contains a `1350lua/` directory. Place that directory directly in `oc/src/`. Revised or test archives may have a marker in the filename and a different internal directory name. Inspect the archive and use the batch confirmed by the team. If the team identifies an archive as a patch, confirm which base it applies to and combine them in a temporary directory before copying the result into `src/`.

```text
dev-site/oc/
  src/
    1351-data-conversion.xlsm
    1351-companion_guild_task_f_data.csv
    1350lua/
      achievement_detail_data.lua_de
      clothes_data.lua_de
      clothes_shop_data.lua_de
      ...
  input/
    V13.5.0.csv
```

Files such as `achievement_detail_data.lua_de` and `clothes_data.lua_de` go directly inside the Lua directory. The expected path is `src/1350lua/clothes_data.lua_de`. Preserve the other archive contents and any existing subdirectories. Contents vary by batch. For example, a package without `clothes_shop_data.lua_de` results in a `SKIP` message. List missing files and the affected data sections, then confirm whether to retain the previous data or request the missing file.

### Prepare Node.js for either update type

Check that Node.js and npm are available in the current environment. The wardrobe generator needs `xlsx`. Run these commands from the parent directory of the two checkouts.

```sh
node --version
npm --version
cd dev-site/oc
npm ci
```

`npm ci` uses `oc/package-lock.json`. If Node.js or npm is missing, use an available Node.js environment or install Node.js with npm if permitted. If setup is blocked, report the failed command and the error.

## Step 4 (version updates only). Generate `dev-site` data and open a pull request

For a game-version update, start from the current `gh-pages` branch of `reanrean/dev-site` and create a separate branch for the update. Run the following from `dev-site/oc` after Step 3 preparation.

```sh
node make_w.js
node make_f.js
```

If Step 1 confirmed a story or guild-stage data update, use `node make_f.js --l` in place of the last command. Save the resulting level and F-list snippets for the later data update.

Check the logs for the selected workbook and guild CSV and review the diff for `dev-site/nk/w.js` and `dev-site/nk/f.js`. With authorized GitHub write access, commit only the generated changes to those two files, push the update branch, and open a PR targeting `gh-pages`. Include the source filenames and any warnings in the PR. Send the user the PR link and wait for their review. Keep the PR open for the final merge pass.

## Step 5 (optional for version updates). Update F-lists and stages in both data repositories

During a game-version update, run this step only if the user confirms that story or guild-stage data needs an update. Use the files generated by `node make_f.js --l` in Step 4. If that option was skipped, run it from `dev-site/oc` with the same release inputs. It writes `nk/f.js` as usual and emits three text files under `oc/output/` for the merges below.

| Generated file | Destination | What to merge |
| --- | --- | --- |
| `levels_nk.txt` | `reanrean/nikkis_choice` at `data/levels.js` | Merge guild weights into `tasksRaw`, story weights into `levelsRaw`, and the relevant bonus entries into `levelBonus`. The story weights are in the second section even though its generated heading says `tasksRaw`. |
| `levels_seal.txt` | [seal100x/nikkiup2u3_data](https://github.com/seal100x/nikkiup2u3_data) at `levels.js` | Merge guild weights into `tasksRaw`, story weights into `levelsRaw`, and the relevant stage skill entries into `addSkillsInfo`. |
| `flist.txt` | `reanrean/nikkis_choice` at `data/flist.js` and `seal100x/nikkiup2u3_data` at `flist.js` | Merge the relevant stage whitelist entries inside each existing `Flist` object. |

The script emits data for many existing stages as well. Apply only the new or changed entries by stage key and keep existing manual entries and unrelated chapters. For a new chapter, also check whether the site's `themeFilter` or `addHintInfo` needs a manual update. These sections are maintained in the destination files.

Review the two files in each repository and check that the JavaScript parses. Open or update one PR per repository targeting `gh-pages` and follow the review and merge process in Step 4.

## Step 6. Verify and update `nikkis_choice/data/wardrobe1.js`

Use the `nikkis_choice` branch from Step 5, or create an update branch from `gh-pages` if Step 5 was skipped. From `dev-site/oc`, run `node make_wardrobe1.js` with the approved input CSV and prepared source files. The generator reads the existing wardrobe from the adjacent `nikkis_choice` checkout to check for duplicates.

1. Read the console log and `output/wardrobe1_lines.txt`. Check `Items`, `Duplicates`, `Errors`, and `Warnings` separately. The script can report issues even when the command exits successfully. Review any missing items or suits, unexpected suit pieces, and duplicate rows.
2. Check that the generated JavaScript rows in `output/wardrobe1_lines.txt` follow the same structure as the existing rows in `wardrobe1.js`. Look for obvious data issues, such as a missing item number, an unexpected category, or a misplaced field. The generated `output/wardrobe1_lines.csv` is for human review.
3. Compare the verified rows with the current `nikkis_choice/data/wardrobe1.js` using the same category and item number. Add verified new rows inside the existing `wardrobe1` array. Skip identical rows that already exist, and update an existing row only for an intended correction. Keep the generated report comments out of the array and set `wardrobe_lastupd` to the confirmed update date. Bring unresolved discrepancies to the user before applying the affected rows.
4. Run `node --check` on the edited `wardrobe1.js` and review the diff. Commit only `data/wardrobe1.js` for this step and update the existing `reanrean/nikkis_choice` PR from Step 5, or open one targeting `gh-pages`. In the review summary, list the added and updated rows, skipped duplicates, and any warnings or issues that need the user's attention. The summary should be enough to review on a phone. Send the PR link and stop for the user's review as described above.

## Step 7. Regenerate the wardrobe and review acquisition changes

Use the `nikkis_choice` update branch containing the Step 6 wardrobe changes. From `dev-site/oc`, run `node make_wardrobe.js` for every update. If Step 1 identified a game-version update, also run `node make_data.js`. For a same-version addition, the generated wardrobe is the only output of these two commands needed in this step.

### Review and apply acquisition changes for a game-version update

`make_data.js` updates the data under `nikkis_choice/data/` and writes `dev-site/oc/output/make_data_source_checks.txt`. The report proposes wardrobe changes, such as older event items becoming available in a shop or through permanent recipes.

1. Skip the candidate rows commented out with `//` for now. Compare the remaining suggestions with the existing `wardrobe1.js` rows by category and item number. Check the existing item version and pay particular attention to nearby versions. Verify older candidates against the release data before including them.
2. Group candidates into suits and individual items. For a suit, check the acquisition of all its regular pieces against the current shop and recipe data, including pieces absent from the report. An event-recipe source (`活动·活动图`) can already mean that players farm one piece and use it in recipes for the rest. The generator can report those existing recipes alongside genuine changes. Apply a suit's source changes only when the whole suit's new acquisition is confirmed. Keep a partially confirmed suit as it is and list it in the review summary.
3. Edit the acquisition source and short source fields of the confirmed rows in `nikkis_choice/data/wardrobe1.js`. Preserve each item's existing version tag and any other acquisition options. For suit completion rewards, keep `套装·<suit name>` as the reward's full source and `<suit name>·套` as its suit field. Update the `套·` part of the short source to match how the regular pieces are now obtained.

   - Use `套·钻` for diamond-shop pieces only or a mix of diamond and gold shop pieces.
   - Use `套·金` when all regular pieces are sold for gold.
   - Use `套·图` when the whole suit moves to permanent recipes.

   If the reward short source is unclear for another acquisition method or mix, use your best guess provisionally in the PR. Flag the proposed label and explain the reason in the review summary so the user can make the final decision.
4. After editing `wardrobe1.js`, run `node make_wardrobe.js` again so `data/wardrobe.js` reflects the confirmed source changes. Summarize the changes in two groups, suits and individual items, with the wardrobe versions, old and new acquisition sources, and any skipped partial suits.

### Update the existing release PRs

- **`nikkis_choice` uses one PR for Steps 5, 6, 7, and 9.** Open it in Step 5 if the F-list and stage files need updating, or in Step 6 if Step 5 is skipped. Add the `data/wardrobe1.js` changes in Step 6. In Step 7, review the diff and add the regenerated `data/wardrobe.js`, any acquisition corrections in `data/wardrobe1.js`, and any data files changed by `make_data.js` for a game-version update. In Step 9, add the guide module changes and, for a game-version update, the regenerated stage score limits.
- **`seal100x/nikkiup2u3_data` uses one PR for Steps 5 and 7.** In Step 7, sync root `wardrobe.js` from the final `nikkis_choice/data/wardrobe.js` for every update. For a game-version update, also sync root `pattern.js` from `nikkis_choice/data/pattern.js`. Update the Seal PR from Step 5 if it exists, or open one targeting `gh-pages`. [Seal data repository](https://github.com/seal100x/nikkiup2u3_data)

Send the user the acquisition summary and PR links for review. Leave the PRs open for the user's final merge pass.

## Step 8 (version updates only). Report wardrobe differences

Run this step only for a game-version update. From `dev-site/oc`, run `node comp_wardrobe.js` using the Step 3 workbook and the current `wardrobe1.js` on the release branch. Read `dev-site/oc/output/comp_wardrobe_report.txt`. The script compares existing wardrobe rows with workbook data and can flag differences in names, categories, item numbers, rarity, attribute grades, and tags.

- For a suspected game change, report the item name, category, item number, and the fields that differ. Show the current wardrobe value and the workbook value. If the workbook has no matching row or the reason is unclear, flag it for review.
- Check for the known display issue in the `青柠苏打·染` rows. The saved report has six workbook IDs with an extra `U+009E` control character just before `·青` (IDs `13580`, `23090`, `61744`, `73036`, `183550`, and `183552`). If this character is the only difference, summarize those entries as the known display issue. Report any additional differences on those IDs separately.

This is a report-only step. Give the user a concise summary and the report, then stop for their decision. If the user requests a correction, apply it to `wardrobe1.js`, regenerate `wardrobe.js`, and sync the affected PRs as in Step 7 before moving on.

## Step 9. Update top-scoring guide modules and regenerate stage score limits when needed

For a game-version update, run `node make_hs.js` from `dev-site/oc` against the current `nikkis_choice` release branch. Run the full job and verify that it writes `nikkis_choice/data/levels-hs.js`. A manual review of the individual scores is optional. For a same-version addition, skip `make_hs.js` and update the guide modules below.

### Add current events and check category coverage

Edit `nikkis_choice/data/top_ajglz_modules.js` using the approved suits, the current `wardrobe.js`, and the existing module conventions.

- Add each new regular event suit to the top of `最新活动`. Use a suit lookup (`searchType` `1`) with the suit name from the wardrobe. If a group needs a specific loose item, follow the existing exact-name format with `searchType` `0`, a search string prefixed with `!`, and mode `名称`.
- Check whether `presetModules()` already puts the suit in another generated category. Use its actual acquisition source and the mappings in `map_src_module` and `map_src_module_past`. For example, `活动·限时登录` is covered by `往期活动·登录`, and supported recharge sources have an existing recharge category. If the generated category includes the suit, add `可删` to its trailing comment in `最新活动`, such as `// 登录 可删`. Keep that row in `最新活动` for now.
- Check relevant ongoing categories that need manual entries. For a new item or reward under `萤光之灵`, follow the existing entries for that character. An entry may use `梦境·<character><number>` in mode `来源` and a second lookup in mode `名称` under the same display title when needed.
- For a large pavilion that draws four or more distinct suits, create an event category for those suits in place of `最新活动` rows. Follow the `活动·幽都诡事录` example. Map the exact acquisition labels used by its suits in `map_src_module`, including both `活动·...` and `抽·...` forms if present. Add a unique `HD-*.html` entry in `modules_top_filename` with a key that exactly matches the category produced by the source map.
- The user normally handles housekeeping. If `最新活动` has more than 30 rows after the additions, point out the count in the review. Leave older rows in place and reserve moves into manually maintained `往期...` categories for when the user chooses to remove them from `最新活动`.

For a same-version addition, finish the module edits here. Continue to the following checks for a game-version update.

### Refresh returned suits and check new chapter categories

- Replace the `往期上架` rows with the suits whose return to a shop or permanent recipe was confirmed and applied in Step 7. Include suits only. If Step 7 found no confirmed returning suits, flag that there is no replacement list. When a returning suit also appears in a manually maintained past-event category, flag it for the user's housekeeping review.
- If Step 5 covered a new story chapter, check its chapter-drop and chapter-recipe suit groups. The previous `卷III-12章掉落` and `卷III-12章图纸` groups added both module rows for the suits and matching `DL-III-12.html` and `TZ-III-12.html` entries in `modules_top_filename`.

### Update the `nikkis_choice` PR

Check that `top_ajglz_modules.js` parses and that any new category has its intended export filename. Add the `data/top_ajglz_modules.js` changes to the existing `nikkis_choice` PR, along with `data/levels-hs.js` if regenerated. Summarize the newly added suits, special categories, any `往期上架` changes, and housekeeping reminders. Stop for the user's review. The user normally merges the release PRs after reviewing this step, completing the data update.

## Step 10. Run `full_top_ajglz` for the categories the user requests

Use the approved `nikkis_choice` wardrobe and guide modules from Step 9. If the data-update PRs have been merged, refresh the local checkouts before opening the generator. For a same-version addition, use the existing `dev-site/nk/w.js` and `dev-site/nk/f.js` from the checkout. For a game-version update, use the files generated in Step 4. Open `dev-site/nk/full_top_ajglz.html` in a browser with both repositories available at the relative paths used by the page. The user's usual workflow is to run the page and download one HTML file per requested category. `最新活动` is the usual category. Run an additional new category only when the user requests it. Ask which category to run if the user has not specified one.

1. Check the displayed `衣柜数据更新日期` against the expected wardrobe update date. If it differs, check that the page loaded the finalized wardrobe and verify the date again before calculating.
2. Click `先看极限` (`genLimit`) and wait for it to finish and show the guide controls.
3. Check `for点点` after the limit calculation. Clicking this checkbox runs `toggle_rmguildhs` on the calculated data.
4. Select the requested category from `模板` and click the upper `计算` button (`calctop`). Wait for the completion message for that category and verify that the generated content is for that category.
5. Click `预览` (`previewHtml`) and check that the expected category and suits appear. Return to the generator and click `下载` (`download_top`) to save that category's `.html` file. For example, `最新活动` exports as `HD-ZuiXinHuoDong.html`. Save the current file before selecting another category, then repeat steps 4 and 5 for that category.

Browser automation can use the same controls or call their handlers in the loaded page. Follow the sequence above so the calculations and export reflect the selected settings.

Return the downloaded HTML files to the user. These files are the team deliverable for the illustrators to make graphics for Weibo.

## Step 11 (version updates only). Export both archives and publish the guide site

Run this step only for a game-version update. For a same-version addition, the workflow ends after Step 10.

Open `dev-site/nk/full_top_ajglz.html` in a fresh browser tab with the finalized release data. Check the wardrobe date again and keep `for点点` unchecked for the whole export. Step 10 uses that checkbox to change the guild-stage calculation data. A fresh page starts with a clean calculation state.

1. Click `先看极限` and wait for the guide controls to appear. This calculation is required on the fresh page.
2. Click `全部计算` (`calcall`). When it finishes, click `一键生成` (`genall_1click`) and save `3-DingPei.zip`.
3. Select the `懒人替换` radio button. Check `版本追溯至`, the staff credit, and the date. Click `一键懒人` (`genLanRen`) and save `11-LanRen.zip`.

In the current `gh-pages` checkout of `aojiaogongluezu/nikkiup2u3`, extract the HTML files from `3-DingPei.zip` directly into `html/3-DingPei/` and those from `11-LanRen.zip` directly into `html/11-LanRen/`. Preserve existing files outside the generated set. Update the `top.html` index if the release adds a category that needs a link. If the release adds a story chapter, also update the root `tuzhi.html` with the new chapter's recipe link. Follow the existing `html/2-TuZhi/GZ.html?III-12` link format.

Copy the updated JavaScript files directly from `nikkis_choice/data/` into the site's `data/` directory, replacing the corresponding files. Copy `wardrobe.js` and `levels-hs.js`, plus `convert.js`, `merchant.js`, `pattern.js`, and `setcategory.js` when they changed. Copy `flist.js` and `levels.js` when Step 5 changed them.

Review the site diff and show the user the exported archives and synced data files. The maintainer normally reviews and pushes the site changes directly to `gh-pages`. Open a PR targeting `gh-pages` for remote review, or push directly if the maintainer explicitly authorizes it for this publication. If a download fails, report which archive is missing and include the error.

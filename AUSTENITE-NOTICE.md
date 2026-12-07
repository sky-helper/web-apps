# Modified version of ONLYOFFICE web-apps

This branch (`austenite`) is a **modified version** of [ONLYOFFICE web-apps](https://github.com/ONLYOFFICE/web-apps)
by Ascensio System SIA, based on tag `v10.0.0.169`. It is distributed under the
GNU Affero General Public License v3 with the additional terms in `LICENSE.txt`.

- Modified by: Austenite (sky-helper), 2026-12-07
- Changes:
  - The File, Collaboration, Protection and Plugins tabs, the header user/edit-mode buttons and the
    status-bar language pickers are always hidden (`apps/common/main/lib/controller/LayoutManager.js`,
    and each editor's `controller/Main.js`).
  - The logo area in the header is hidden (`apps/common/main/lib/view/Header.js`). The About (ⓘ) panel
    states that this is a version of ONLYOFFICE by Ascensio System SIA modified by Austenite on 2026-12-07,
    with links to the GNU AGPL v3 and to this source (`apps/common/main/lib/view/About.js`).
- No trademark or logo rights of Ascensio System SIA are granted or claimed.

The full source of this modified version is this branch. Build it the same way as upstream
(`build/` with grunt, `PRODUCT_VERSION=10.0.0 BUILD_NUMBER=169`).

# Modified version of ONLYOFFICE web-apps

This branch (`austenite`) is a **modified version** of [ONLYOFFICE web-apps](https://github.com/ONLYOFFICE/web-apps)
by Ascensio System SIA, based on tag `v10.0.0.169`. It is distributed under the
GNU Affero General Public License v3 with the additional terms in `LICENSE.txt`.

- Modified by: Austenite (sky-helper), 2026-12-07
- Changes:
  - The File, Collaboration, Protection and Plugins tabs, the header user/edit-mode buttons and the
    status-bar language pickers are always hidden (`apps/common/main/lib/controller/LayoutManager.js`,
    and each editor's `controller/Main.js`).
  - The logo area shows a notice that this is a modified version based on ONLYOFFICE, with a link to
    this source (`apps/common/main/lib/view/Header.js`, `apps/common/main/resources/less/header.less`).
- No trademark or logo rights of Ascensio System SIA are granted or claimed.

The full source of this modified version is this branch. Build it the same way as upstream
(`build/` with grunt, `PRODUCT_VERSION=10.0.0 BUILD_NUMBER=169`).

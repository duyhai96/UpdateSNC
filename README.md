# UpdateSNC - Snapchat Auto Reg Online Update Repository

Kho luu tru ban cap nhat truc tuyen cho cong cu Snapchat Auto Reg ADB.

- **Phien ban:** v2.4.3
- **Ngay phat hanh:** 2026-12-29
- **Tieu de:** Ban cap nhat v2.4.3 - Khac phuc triet de Deadlock treo UI khi chuyen tab Camoufox / nhung Scrcpy

### Noi dung cap nhat:
- Khac phuc 100% loi treo UI (Deadlock SetWindowPos tren OverlayWindow do InvokeRequired=false khi Handle chua tao bi Worker Thread chiem HWND)
- Chuyen toan bo thao tac nhung/resize Scrcpy va SyncOverlay sang bat dong bo SWP_ASYNCWINDOWPOS + ShowWindowAsync va bo co WS_EX_CONTROLPARENT
- An Overlay hieu ung cham khi mo tab Camoufox Web / MiChanger Pro va dua quet ADB du phong sang luong ngam

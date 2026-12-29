# UpdateSNC - Snapchat Auto Reg Online Update Repository

Kho luu tru ban cap nhat truc tuyen cho cong cu Snapchat Auto Reg ADB.

- **Phien ban:** v2.4.8
- **Ngay phat hanh:** 2026-12-30
- **Tieu de:** Ban cap nhat v2.4.8 - Sua triet de loi go ban phim may tinh bi nhan 3 ky tu (chuan xac 1:1)

### Noi dung cap nhat:
- Sua triet de loi go phim so/chu/ky hieu bi nhan 3 ky tu (vi du go '1' ra '111'): Tach bach nhom phim ky tu (chi gui duy nhat 1 lenh WM_CHAR -> SDL_TEXTINPUT, khong gui WM_KEYDOWN tranh SDL_PumpEvents tu sinh KEYCODE + TranslateMessage) va nhom phim dieu huong (Backspace, Enter, Delete, Mui ten)
- Bo sung chot chan GetMessageTime chong xu ly trung thong diep phim va giu focus on dinh tren ScrcpyContainerPanel

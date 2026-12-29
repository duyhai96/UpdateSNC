# UpdateSNC - Snapchat Auto Reg Online Update Repository

Kho luu tru ban cap nhat truc tuyen cho cong cu Snapchat Auto Reg ADB.

- **Phien ban:** v2.3.8
- **Ngay phat hanh:** 2026-12-29
- **Tieu de:** Ban cap nhat v2.3.8 - Fix vao Profile->Settings 1 cham & Sua loi lech Build.BRAND vs FINGERPRINT gay SS03/Lock acc

### Noi dung cap nhat:
- Khac phuc triet de loi vao Profile xong bam thoat ra: Phan biet chuan xac Profile that (ke ca khi resource-id bi obfuscate) va bam thang banh rang Settings goc tren phai
- Phat hien & sua loi cuc nang trong BuildPropBuilder/DeviceDatabase ghi nham Manufacturer ('HMD Global', 'Google', 'Xiaomi') đe len Brand ('Nokia', 'google', 'Redmi') lam lech Build.FINGERPRINT gay SS03/Lock acc
- An development_settings_enabled=0, bo sung Verified Boot green va uu tien Xac thuc Email truoc khi Bat 2FA

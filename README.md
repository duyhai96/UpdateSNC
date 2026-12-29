# UpdateSNC - Snapchat Auto Reg Online Update Repository

Kho luu tru ban cap nhat truc tuyen cho cong cu Snapchat Auto Reg ADB.

- **Phien ban:** v2.4.2
- **Ngay phat hanh:** 2026-12-29
- **Tieu de:** Ban cap nhat v2.4.2 - Fix dong den Status tren bang Thiet Bi & Fix Camoufox bao CAPTCHA/Verify som dong cua so

### Noi dung cap nhat:
- Khac phuc triet de loi dong thiet bi bi to nen den (#282828) sau buoc nhay canh bao lam chu Status khong nhin thay
- Camoufox Web: Bo dem false-positive 6 giay tren /v2/captcha (cho phep trang SSO tai qua mang DT sang /v2/password), di thang SSO + Referer chuan va loc GPU cu
- Khi bat 'Hien Web' ma gap Verify that: Giu cua so cho ban bam Verify xong tu dong dien tiep Password -> 2FA -> Next -> Skip -> Luu Cookie & Tu dong dong (hoac bam X dong de qua luot moi)

# آموزش گرفتن خروجی OVF / OVA از ماشین مجازی در VMware Workstation

LINK Download OVFTOOLS :  https://developer.broadcom.com/tools/open-virtualization-format-ovf-tool/latest

در VMware Workstation به صورت پیش‌فرض امکان گرفتن خروجی مستقیم **OVF Template** وجود ندارد (گزینه Export غیرفعال است). برای این کار باید از ابزار رسمی **VMware OVF Tool** استفاده کنیم.

---

## پیش‌نیازها
- نصب **VMware Workstation** (ماشین مجازی شما روی آن ساخته شده باشد)
- دانلود و نصب [VMware OVF Tool](https://developer.vmware.com/web/tool/ovf)

---

## مراحل کار

### 1. پیدا کردن فایل VMX
هر ماشین مجازی در VMware Workstation یک فایل کانفیگ با پسوند `.vmx` دارد. مسیر پیش‌فرض ذخیره‌سازی معمولاً به شکل زیر است:

C:\Users<UserName>\Documents\Virtual Machines<VM-Name><VM-Name>.vmx


---

### 2. باز کردن PowerShell
- در ویندوز، PowerShell را باز کنید.  
- سپس به پوشه‌ای که OVF Tool نصب شده بروید (معمولاً مسیر زیر):

```powershell
cd "C:\Program Files\VMware\VMware OVF Tool\"


3. اجرای دستور OVF Tool
گرفتن خروجی OVF:
.\ovftool.exe "C:\Users\<UserName>\Documents\Virtual Machines\Windows10\Windows10.vmx" "D:\Export\Windows10.ovf"


گرفتن خروجی OVA (تک فایل):
.\ovftool.exe "C:\Users\<UserName>\Documents\Virtual Machines\Windows10\Windows10.vmx" "D:\Export\Windows10.ova"

4. نکات مهم

ماشین مجازی باید خاموش (Powered Off) باشد.

اگر نام فایل یا پوشه فاصله (space) دارد، حتماً داخل " قرار دهید.

در صورت مشاهده خطاهای جزئی می‌توانید از پارامتر --lax استفاده کنید:
.\ovftool.exe --lax "C:\Path\VM.vmx" "D:\Export\VM.ova"


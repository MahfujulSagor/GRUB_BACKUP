# GRUB_BACKUP

## Restore EFI backup
- Boot into a live Arch ISO → mount your EFI → copy backup back:
```bash
sudo mount /dev/nvme0n1p1 /mnt  # replace with your EFI
sudo cp -r /mnt/efi_backup/* /mnt/
```
- or Reinstall Grub
```bash
sudo arch-chroot /mnt
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```
👉 So the backup point is just a copy of /boot/efi. If GRUB fails, restore it.

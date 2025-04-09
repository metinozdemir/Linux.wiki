yeni disk eklendi  

fdisk'te /dev/sdb göründü  

#fdisk /dev/sdb   

#n -> p -> enter -> enter   

-- Linux tipinde bir partition oluştu şimdi bunu lvm tipine çevireceğiz  

#t -> 8e  

-- Linux LVM'e çevrildi  

#w  

-- Disk tablosuna kaydedildi  

#pvcreate /dev/sdb1  

-- Physical Volume /dev/sdb1 partition'u tanımlandı  **pvs ** ya da **pvdisplay **ile görüntüleyebiliyoruz  

#vgcreate metinvg /dev/sdb1  

-- Volume Group metinvg adı ile oluşturuldu ve /dev/sdb1 PV ile bağlandı  **vgs** ya da **vgdisplay** ile görüntüleyebiliyoruz  

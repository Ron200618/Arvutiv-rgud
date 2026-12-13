<img width="572" height="470" alt="image" src="https://github.com/user-attachments/assets/c39dad88-a27e-46f4-8ce0-99684a9ed3b2" />

<img width="570" height="141" alt="image" src="https://github.com/user-attachments/assets/3dddc727-e8c2-46e0-b3d9-990756b94284" />

# Küsimus 1: Mida teeb host_key_checking = False?
Vastus: See rida keelab SSH-võtmete kontrollimise (Known Hosts).

Seadistusfailis `ansible.cfg` näeb see välja nii:

```ini
[defaults]
host_key_checking = False
```

● Miks see kasulik on? Tavaliselt küsib SSH esmakordsel ühendumisel: "Are you sure you want
to continue connecting (yes/no)?".
Automaatika puhul (nagu Ansible) jääks protsess siinkohal
seisma, oodates kasutaja sisendit.● Laboris: Kuna loome ja kustutame virtuaalmasinaid tihti, muutuvad nende identiteedid. See
seade lubab Ansiblel kohe tööle hakata ilma käsitsi kinnitamata.

<img width="567" height="400" alt="image" src="https://github.com/user-attachments/assets/07a19b01-bc61-4414-a87c-bd38b96e477e" />

<img width="577" height="467" alt="image" src="https://github.com/user-attachments/assets/d0f763de-9484-4568-866b-4a9977b93804" />

<img width="569" height="360" alt="image" src="https://github.com/user-attachments/assets/9fc364cf-f070-4974-b463-27a03efb2bd7" />

<img width="573" height="363" alt="image" src="https://github.com/user-attachments/assets/dfadf5bd-67a1-4d31-8f3d-331d05fa93a3" />
JÄTK
<img width="566" height="212" alt="image" src="https://github.com/user-attachments/assets/008a3068-4aeb-4744-a6f5-630f1db73f4b" />

<img width="572" height="358" alt="image" src="https://github.com/user-attachments/assets/edf941bb-f8cc-4581-8de2-23b3c073d89b" />

<img width="573" height="546" alt="image" src="https://github.com/user-attachments/assets/211a0e03-407e-446a-a054-fa78f8fd1855" />

# ❓ Küsimus 2: Mida see käsk väljastab? Ära lisa pilti (sest see on
liiga pikk), vaid kirjelda lühidalt, mis infot sa seal näed. Vastus: See
kogub kõik andmed Debianis RAM,CPU,KUUPÄEVAD,
FAILID,IP,MAC, et nende andmetel teha automatsioone vastavalt
vajadustele.

<img width="571" height="401" alt="image" src="https://github.com/user-attachments/assets/29889143-f25a-4680-9873-264fc3722d59" />

<img width="572" height="268" alt="image" src="https://github.com/user-attachments/assets/72f11bfd-bcad-4123-9530-b68bae0a9e10" />


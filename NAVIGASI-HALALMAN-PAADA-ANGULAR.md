
***

1. cama membuat navigasi pada angular caranya pertama on server terlebih dahulu dengan cara buka cmd, lalu ng serve

![4](https://user-images.githubusercontent.com/62318627/77913262-264aa400-72be-11ea-888d-80516cc8169a.png)

***

2. setelah itu masuk localhost:4200 untuk menampilkan project yang akan kita buat

![5](https://user-images.githubusercontent.com/62318627/77913405-67db4f00-72be-11ea-954b-16940026f540.png)

***

3. selanjutnya buka file project kita pada directoy user, lalu klik kanan pilig git bash
![13](https://user-images.githubusercontent.com/62318627/77913610-c1dc1480-72be-11ea-991f-bc1ff4e20b6b.PNG)

***

4. setelah itu buat folder pages home student sama teacher project ke directory

![14](https://user-images.githubusercontent.com/62318627/77913690-e7691e00-72be-11ea-9f94-eb492b533554.PNG)

***

5. setelah selesai di buat, maka edit project app.vomponent yang terdapat pada folder src

![15](https://user-images.githubusercontent.com/62318627/77913939-4dee3c00-72bf-11ea-9827-5478adf5dbf2.PNG)

***

6. setelah itu buka app.moduls untuk mencoppy import deklarasinya nya

![111](https://user-images.githubusercontent.com/62318627/77914387-0a480200-72c0-11ea-83c4-1e981d433351.PNG)

***

7. sapabila sudah maka lanjut ke app-routing module, buat {path: 'home',component:HomeComponent }, lalu buat sama di ganti namanya student dan teacher

![111](https://user-images.githubusercontent.com/62318627/77914565-51ce8e00-72c0-11ea-88c6-8bfcec1fa3cd.PNG)

***

8. masih di app-routing module, setelah itu jangan lupa masukkan import { TeacherComponent } from './pages/teacher/teacher.component'; jangan lupa home dan studentnya

![121](https://user-images.githubusercontent.com/62318627/77914863-c1447d80-72c0-11ea-8fe2-982f1629fabe.PNG)

***

9. setelah selesai mengedit di app-routing modul, maka akan di panggil di app.componen dengan <router-outlet></router-outlet>

![31322](https://user-images.githubusercontent.com/62318627/77915338-80009d80-72c1-11ea-95ac-31bd7cf0226c.PNG)

***

10. maka hasil tampilannya sebagai berikut di localhost:4200

![13s](https://user-images.githubusercontent.com/62318627/77915528-da016300-72c1-11ea-9d43-b0cbc1757fb3.PNG)

***

11. untuk isi per link bisa di isikan pada teacher atau home atau student.component

![asasa](https://user-images.githubusercontent.com/62318627/77915643-04532080-72c2-11ea-90dc-46730441eaf6.PNG)

***
setelahs emua dirasa sudah, langkah terahir tinggal meng UP data yang telah di edit ke git hub dengan cara sebagai berikut

![WhatsApp Image 2020-03-30 at 21 45 08](https://user-images.githubusercontent.com/62318627/77927004-0375bb00-72d1-11ea-9977-181b63f4b0db.jpeg)

***

    
    
 



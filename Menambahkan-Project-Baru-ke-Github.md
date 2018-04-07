1. buka terminal/gitbash dan arahkan ke folder project.
2. inisialisasikan git ke project melalui terminal atau gitbas dengan perintah:
> `git init`
3. Remote project ke git dengan perintah:
> `git remote add origin alamatrepo`
4. Tambahkan semua file untuk di commit ke git denga perintah:
> `git add .`
5. Commit file memberikan status file yang siap di push(dimasukkan) ke github dengan perintah:
> `git commit -m "message"`
6. Push(Masukkan) project ke github dengan perintah:
> `git push -u origin master` 

> note: -u hanya digunakan untuk project pertama kali, setelah itu tidak diperlukan, langsung origin

Project baru berhasil ditambahkan ke github ^_^

7. untuk mengambil perubahan baru dari github 
> `git pull origin master`
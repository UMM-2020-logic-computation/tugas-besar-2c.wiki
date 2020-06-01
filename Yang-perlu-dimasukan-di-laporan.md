Langkah - Langkah Penggunaan App Kejainapa

Jalankan program Kerjainapa(jar/exe).
1. Klik Daftar untuk membuat akun baru, isi semua textfield kemudian klik daftar.
2. Kembali ke tampilan login, masukan nim yang sudah didaftarkan sebelumnya, kemudian klik login.
3. Setelah itu untuk menambahkan sebuah tugas baru, isi textfield Judul dan ‘Batas Waktu’, Kemudian klik ‘Tambah Tugas’
4. Setelah tugas muncul di tabel, kamu bisa meng-klik icon centang untuk menandai tugas yang telah selesai dan icon tempat sampah untuk menghapus tugas.
5. Klik keluar untuk logout, kemudian close programnya.

Beberapa Coding yang berhubungan Materi

1. Validasi apakah textfield kosong atau tidak

signUpButton.disableProperty().bind(new BooleanBinding() {
            {
                super.bind(nimField.textProperty(),
                        nameField.textProperty(),
                        majorField.textProperty(),
                        gradeField.textProperty());
            }
            @Override
            protected boolean computeValue() {
                return (Validation.textIsEmpty(nimField) ||
                        Validation.textIsEmpty(nameField) ||
                        Validation.textIsEmpty(majorField) ||
                        Validation.textIsEmpty(gradeField));
            }
        });

Nilai kembalian yang benar adalah jika semua textField terisi yang artinya pengecekan validasi akan menghasilkan false, sehingga semua nilai yang benar jika dan hanya jika validasinya menghasilkan nilai false, false, false, false.

2. Pendaftaran new user

//coding create user is here
timer = new Timeline(new KeyFrame(Duration.seconds(1), e -> {
                timeSeconds--;
                if (timeSeconds >= 9) {
                       if(nimCheck)
                             primaryStage.setScene(new Loading().getDaftarNoticeScene(
                                   primaryStage, primaryScane, "Pendaftaran Berhasil!"));
                        else
                             primaryStage.setScene(new Loading().getDaftarNoticeScene(
                                   primaryStage, scene, "Nim sudah terdaftar!"));
                                timer.stop();
                }else if(timeSeconds <= 0){
                        primaryStage.setScene(new Loading().getDaftarNoticeScene(
                               primaryStage, scene, "Cek Koneksi Internet Mu!"));
                }
}));
//di bawah adalah potongan coding Listener untuk mengabil data dari database
public void onDataChange(DataSnapshot dataSnapshot) {
                if (dataSnapshot.child("Account").hasChild(nim)) {
                    nimCheck = false;
                }else{
                    nimCheck = true;
                    // Coding pembuatan user
                }
                timeSeconds = 100;
}

Ada tiga variabel.
A = Pendaftaran berhasil.
B = Terkoneksi sebelum batas waktu habis.
C = Nim belum terdaftar.
Hasil yang diinginkan :
C -> A ^ B
Pendaftaran berhasil jika dan hanya jika Terkoneksi sebelum batas waktu habis dan Nim belum terdaftar.

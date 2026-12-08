# tugas-materi.8-ARRAY-
pengumpulan tugas ARRAY 


#include <iostream>
#include <string>
using namespace std;

int main() {
    string nama;
    // Array berdimensi satu untuk menyimpan 3 komponen nilai:
    // indeks [0] = Tugas, [1] = UTS, [2] = UAS
    float nilai[3];
    float nilai_murni[3];
    float nilai_akhir;
    char grade;

    cout << "== Input Data Nilai ==\n";
    cout << "Nama Mahasiswa : ";
    getline(cin, nama);
    cout << "Nilai Tugas    : ";
    cin >> nilai[0];
    cout << "Nilai UTS      : ";
    cin >> nilai[1];
    cout << "Nilai UAS      : ";
    cin >> nilai[2];

    // Menghitung nilai murni masing-masing komponen
    nilai_murni[0] = nilai[0] * 30 / 100; // 30% Tugas
    nilai_murni[1] = nilai[1] * 30 / 100; // 30% UTS
    nilai_murni[2] = nilai[2] * 40 / 100; // 40% UAS

    // Menghitung nilai akhir dari jumlah nilai murni
    nilai_akhir = nilai_murni[0] + nilai_murni[1] + nilai_murni[2];

    // Menentukan grade sesuai ketentuan soal
    if (nilai_akhir >= 80) {
        grade = 'A';
    } else if (nilai_akhir >= 70) {
        grade = 'B';
    } else if (nilai_akhir >= 59) {
        grade = 'C';
    } else if (nilai_akhir >= 50) {
        grade = 'D';
    } else {
        grade = 'E';
    }

    // Menampilkan hasil perhitungan
    cout << "\n== Hasil Akhir ==\n";
    cout << "Nama Mahasiswa    : " << nama << endl;
    cout << "Nilai Murni Tugas : " << nilai_murni[0] << endl;
    cout << "Nilai Murni UTS   : " << nilai_murni[1] << endl;
    cout << "Nilai Murni UAS   : " << nilai_murni[2] << endl;
    cout << "Nilai Akhir       : " << nilai_akhir << endl;
    cout << "Grade             : " << grade << endl;

    return 0;
}
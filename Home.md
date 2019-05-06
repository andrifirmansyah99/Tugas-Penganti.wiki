
batas[100];
int a,b,c,d;

void inputdata()
{    cout<<"\nJumlah Data Yang dimasukkan : ";
	 cin>>b;
  d=0;
  for(c=0;c<b;c++)
  {
  d=d+1;
  cout<<"\nData ke-"<<d<<endl;
  cout<<"id\t: ";cin>>batas[a].id;
  cout<<"Nama\t: ";cin>>batas[a].nama;
  cout<<"alamat	\t: ";cin>>batas[a].alamat	;
  cout<<"sakit\t: ";cin>>batas[a].sakit	;
  a++;
  }system ("cls");
  }



void lihatdata()
{int i,j;
 cout<<"\n================================Menampilkan Data===============================\n\n";
 cout<<"===============================================================================\n";
 cout<<"||\tNO\t||\tid\t||\tNama\t\t||\talamat	\t||\tsakit \t||\n";
 j=0;
 for(i=0;i<a;i++)
 {j=j+1;
  cout<<"===============================================================================\n";
  cout<<"||\t"<<j<<"\t||";
  cout<<batas[i].id<<"\t||";
  cout<<batas[i].nama<<"\t\t\t||";
  cout<<batas[i].alamat	<<"\t\t||";
  cout<<batas[i].sakit	<<"\t\t||";
  cout<<endl;
  }
  cout<<"=============================================================================== ";
  getch();
  system ("cls");
  }

void hapusdata()
{int x,y;
 cout<<"Hapus data ke-";
 cin>>x;
 y=x-1;
 a--;
 for(int i=y;i<a;i++)
 {batas[i]=batas[i+1];}
 system ("cls");
 cout<<"\n\n\n\n\n\n\n\n\n++++++++++++++++++++++++++++++ Data ke-"<<x<<" Berhasil dihapus ++++++++++++++++++++++++++++++";
 getch();
 system ("cls");
}

void editdata(){
int k,l;
int i,j;
 cout<<"\n================================Menampilkan Data===============================\n\n";
 cout<<"===============================================================================\n";
 cout<<"||\tNO\t||\tid\t||\tNama\t\t||\talamat	\t||\tsakit \t||\n";
 j=0;
 for(i=0;i<a;i++)
 {j=j+1;
  cout<<"===============================================================================\n";
  cout<<"||\t"<<j<<"\t||";
  cout<<batas[i].id<<"\t||";
  cout<<batas[i].nama<<"\t\t\t||";
  cout<<batas[i].alamat	<<"\t\t||";
  cout<<batas[i].sakit	<<"\t\t||";
  cout<<endl;
  }
cout<<"Masukan Data yang akan diedit : ";
cin>>k;
l=k-1;
cout<<"id\t: ";cin>>batas[l].id;
cout<<"Nama\t: ";cin>>batas[l].nama;
cout<<"alamat	\t: ";cin>>batas[l].alamat	;
cout<<"sakit	\t: ";cin>>batas[l].sakit	;
lihatdata();
}

int main()
{     int pilih;
 char w;
 system ("cls");
  awal:
  cout<<"\n================================ PILIHAN MENU =================================";
  cout<<"\n1. Masukkan data pasien";
  cout<<"\n2. Hapus Data";
  cout<<"\n3. Lihat Data";
  cout<<"\n4. Edit Data";
  cout<<"\n5. Keluar";
  cout<<"\n\nMasukkan Pilihan : ";
  cin>>pilih;
  if(pilih==1)
   {
   system ("cls");
   inputdata();
   goto awal;
   }
  if(pilih==2)
   {
   system ("cls");
   hapusdata();
   goto awal;
   }
  if(pilih==3)
   {
   system ("cls");
   lihatdata();
   goto awal;
   }
  if(pilih==4)
   {
   system ("cls");
   editdata();
   goto awal;
   }
  if(pilih==5)
   {
   system ("cls");
   cout<<"\n\n\n\n\n\n\n\n                     APAKAH ANDA YAKIN KELUAR DARI PROGRAM??\n\n";
   cout<<"                         [Y]                         [N]                  \n"<<endl;
   cout<<"                                         ";cin>>w;
   if(w=='y'||w=='Y')
    {system ("cls");
    cout<<"\n\n\n\n\n******************************* PROGRAM SELESAI *******************************";}
   if(w=='n'||w=='N')
           {
		   system ("cls");
		   goto awal;
		   }
		   }
  else
   {
   system ("cls");
   cout<<"Pilihan 1-5";
   getch();
   system ("cls");
   goto awal;
   }
}

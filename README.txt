#include <iostream>
#include <iomanip>
#include <cstdlib>

using namespace std;

class StudentReport
{
   public:
   string name;
   int Roll_num;
   float Marks[6],Total=0;
   void input()
   {
      cout<<"-Name:";
      cin.ignore();
      getline(cin,name);
      cout<<"-Roll Number:";
      cin>>Roll_num;
      cout<<"-Marks(S1-S6)\n";
      for(int i=0;i<6;i++)
      {
         cout<<"S"<<i+1<<": ";
         cin>>Marks[i];
         while(Marks[i]>100||Marks[i]<0){cout<<"!! The Mark Should Be (0-100) !!\n";cout<<"S"<<i+1<<": ";cin>>Marks[i];}
         Total+=Marks[i];
      }
   }
   void Update_Marks()
   {
      Total=0;
      cout<<"-Marks(S1-S6)\n";
      for(int i=0;i<6;i++)
      {
         cout<<"S"<<i+1<<": ";
         cin>>Marks[i];
         while(Marks[i]>100||Marks[i]<0){cout<<"!! The Mark Should Be (0-100) !!\n";cout<<"S"<<i+1<<": ";cin>>Marks[i];}
         Total+=Marks[i];
      }
   }
   void Display()
   {
      cout<<setw(11)<<Roll_num<<"| "<<setw(22)<<name<<"| ";
      for(int i=0;i<6;i++)
      {
         cout<<setw(4)<<Marks[i];
      }
      cout<<"| "<<setw(11)<<Total;
      cout<<"| "<<setw(11)<<Total/6;
      if(Total/6>=85){cout<<"| "<<"A";}
      if(Total/6<85&&Total/6>=75){cout<<"| "<<"B+";}
      if(Total/6>=65&&Total/6<75){cout<<"| "<<"B";}
      if(Total/6>=50&&Total/6<65){cout<<"| "<<"C";}
      if(Total/6<50){cout<<"| "<<"F";}
     
   }

};

int main()
 {
   int num_menu,num,num_S;
   char choice;
   int count=1;        
   bool found=0;      //bool to define if the student is (found) or (not)
   StudentReport student[100];   
   while (true)
   {
      
      cout<<"\n1. Add Students\n2. Display All Students\n3. Search Student\n4. Update Marks\n5. Exit"<<endl;
      cin>>num_menu;
      system("cls");
      if(num_menu==1)           //Add students 
      { 

         cout<<"Number of students:";
         cin>>num_S;
         for(int i=0;i<num_S;i++)
         {
            cout<<"Student"<<count<<":\n";                        
            student[count].input();   
            for(int j=1;j<=count-1;j++)
            {  
               if(count==1){break;}
               if(student[count].name==student[j].name)
               {
                  cout<<"ERROR... student"<<count<<"'s name is already exist.\nDo you want to change it or delete it ?(C/D)\n";
                  cin>>choice;
                  if(choice=='C'||choice=='c'){cout<<"student name: ";cin>>student[count].name;}
                  if(choice=='D'||choice=='d'){cout<<"You deleted student"<<count<<endl;count-=1;}
               }
               if(student[count].Roll_num==student[j].Roll_num)
               {
                  cout<<"ERROR... student"<<count<<"'s roll number is already exist.\nDo you want to change it or delete it ?(C/D)\n";
                  cin>>choice;
                  if(choice=='C'||choice=='c'){cout<<"Roll Number: ";cin>>student[count].Roll_num;}
                  if(choice=='D'||choice=='d'){cout<<"You deleted student"<<count<<endl;count-=1;}
               }
            }
            count++;
            system("cls");
         }

      } 
      else if(num_menu==2)      //Display All
      {
         cout<<left<<"Roll Number"<<setw(24)<<"| Name"<<setw(26)<<"| Marks(S1-S6)"<<"| "<<setw(11)<<"Total"<<setw(13)<<"| %   "<<"| Grade"<<endl;
         cout<<"------------------------------------------------------------------------------------------------\n";
         for(int i=1;i<=count-1;i++)
         {
         student[i].Display();
         cout<<endl;
         }
         cout<<"\n------------------------------------------------------------------------------------------------\n";
      }  
      else if(num_menu==3)   //search
      {
         found=0;
         cout<<"Search by student roll number: ";
         cin>>num;
         for(int i=1;i<=count-1;i++)
         {
            
            if(num==student[i].Roll_num)
            {
               found=1;
               cout<<"------------------------------------------------------------------------------------------------\n";
               cout<<"Student Found!\n";
               cout<<left<<setw(11)<<"Roll Number"<<setw(24)<<"| Name"<<setw(26)<<"| Marks(S1-S6)"<<"| "<<setw(11)<<"Total"<<setw(13)<<"| %   "<<"| Grade"<<endl;
               cout<<"------------------------------------------------------------------------------------------------\n";
               student[i].Display();
               break;
            }
         }
         if(!found)
         {
            cout<<"------------------------------------------------------------------------------------------------\n";
            cout<<"NOT Found!\n";
            cout<<"------------------------------------------------------------------------------------------------\n";
         }
         else{cout<<"\n------------------------------------------------------------------------------------------------\n";}
      }   
      else if(num_menu==4)    //Update
      {
         found=0;
         cout<<"Enter student roll number: ";
         cin>>num;
         for(int i=0;i<=count-1;i++)
         {
            if(num==student[i].Roll_num)
            {
               found=1;
               cout<<"------------------------------------------------------------------------------------------------\n";
               cout<<"Student Found!\n";
               cout<<"------------------------------------------------------------------------------------------------\n";
               student[i].Update_Marks();
               break;
            }
         }
          if(!found)
         {
            cout<<"------------------------------------------------------------------------------------------------\n";
            cout<<"NOT Found!\n";
            cout<<"------------------------------------------------------------------------------------------------\n";
         }
         else{cout<<"------------------------------------------------------------------------------------------------\n";}
      } 
      else if(num_menu==5){return 0;}    //exit
  
   }
   
 }
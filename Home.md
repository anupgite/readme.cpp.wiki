Welcome to the readme.cpp wiki!
#include<iostream>
using namespace std;

class weather_report
{
	public:
		int day, amt_rain, amt_snow;
		float high_temp, low_temp;
		
		void accept_data();
		void display_data();
		
	
	friend float average(weather_report obj[]);

	weather_report()
	{
		day=99;
		high_temp=999;
		low_temp=-999;
		amt_rain=0;
		amt_snow=0;
	}
};


void weather_report::accept_data()
{
	cout<<"Enter the day ";
	cin>>day;
	cout<<"Enter Highest Temperature ";
	cin>>high_temp;
	cout<<"Enter Lowest Temperature ";
	cin>>low_temp;
	cout<<"Enter amount of rain ";
	cin>>amt_rain;
	cout<<"Enter amount of snow ";
	cin>>amt_snow;
}



void weather_report::display_data()
{
	
	cout<<day<<"\t    "<<high_temp<<"\t\t   "<<low_temp<<"\t\t    "<<amt_rain<<"\t\t    "<<amt_snow<<"\n";
}



float average(weather_report obj[10],int n)
{
	float sum1=0.00,sum2=0.00,sum3=0.00,sum4=0.00;
      	float avg_high_temp, avg_low_temp, avg_amt_rain, avg_amt_snow;
	
	for(int i=0;i<n;i++)
	{
		sum1=sum1+obj[i].high_temp;
		sum2=sum2+obj[i].low_temp;
		sum3=sum3+obj[i].amt_rain;
		sum4=sum4+obj[i].amt_snow;
	}

		avg_high_temp=sum1/n;
		avg_low_temp=sum2/n;
		avg_amt_rain=sum3/n;
		avg_amt_snow=sum4/n;


		cout<<"Avg_High_Temp"<<"\t"<<"Avg_Low_Temp"<<"\t"<<"Avg_Amt_of_Rain"<<"\t\t"<<"Avg_Amt_of_Snow\n";
		cout<<"_____________"<<"\t"<<"____________"<<"\t"<<"_______________"<<"\t\t"<<"_________________\n";
		cout<<avg_high_temp<<"\t\t "<<avg_low_temp<<"\t\t\t "<<avg_amt_rain<<"\t\t\t "<<avg_amt_snow<<"\n";
}

			

int main()
{
	weather_report obj[10];
	int choice,no_data,i;
	

	do
	{
	cout<<"*************M.E.N.U**************\n";
	cout<<"1.Enter Data\n";
	cout<<"2.Display Data\n";
	cout<<"3.Display Average\n";
	cout<<"4.Exit\n";
	cout<<"Enter your choice ";
	cin>>choice;
	switch(choice)
	{
		case 1: cout<<"Enter the number of records to be entered ";
			cin>>no_data;
			for(i=0;i<no_data;i++)
			{
				obj[i].accept_data();
			}
				break;

		case 2:  cout<<"DAY"<<"\t"<<"High_Temp"<<"\t"<<"Low_Temp"<<"\t"<<"Amt of Rain"<<"\t"<<"Amt of Snow\n";
			 cout<<"___"<<"\t"<<"_________"<<"\t"<<"________"<<"\t"<<"___________"<<"\t"<<"___________\n";
			 for(i=0;i<no_data;i++)
			 {
				obj[i].display_data();
			 }
				break;

		case 3: 	
				average(obj,no_data);
				
				break;

		case 4:  return 0;

		default: cout<<"Invalid Choice\n";
	}
	}while(choice!=4);
return 0;
}

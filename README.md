import java.util.*;
class BookingTickets {
	Scanner sc = new Scanner(System.in);
	int id=1;
	int capacity=1;
	int Rac=1;
	int Waiting=1;
	BookingTickets() {

	}
	ArrayList<BookingTickets> store =new ArrayList<>();
    ArrayList<BookingTickets> RacT =new ArrayList<>();
	ArrayList<BookingTickets> WaitingT =new ArrayList<>();
	int age;
	int Bookingid;
	String name;
	BookingTickets(int Bookingid,String name,int age) {
		this.Bookingid=Bookingid;
		this.name=name;
		this.age=age;
	}
	public void Book() {
		if(capacity!=0) {
			sc.nextLine();
			System.out.println("Enter your name:");
			String name=sc.nextLine();
			System.out.println("Enter your age:");
			int age =sc.nextInt();
			store.add(new BookingTickets(id,name,age));
			id++;
			capacity--;
			System.out.println("Tickets Booked Succeessfully.");
		}
		else if(capacity==0 && Rac!=0) {
		    sc.nextLine();
			System.out.println("Enter your name:");
			String name=sc.nextLine();
			System.out.println("Enter your age:");
			int age =sc.nextInt();
			RacT.add(new BookingTickets(id,name,age));
			id++;
			Rac--;
		}
		else if(Rac==0 && Waiting!=0) {
		    sc.nextLine();
			System.out.println("Enter your name:");
			String name=sc.nextLine();
			System.out.println("Enter your age:");
			int age =sc.nextInt();
			WaitingT.add(new BookingTickets(id,name,age));
			id++;
			Waiting--;
		}
		else {
			System.out.println("Tickets Not Available.");
		}
	}
	public void PrintT() {
		for(BookingTickets B:store) {
			System.out.println("Ticket Id:"+B.Bookingid + "Name:"+B.name + "Age:"+B.age);
		}
	}
	public void RShow() {
	    if(RacT.size()>0){
		for(BookingTickets B:RacT) {
			System.out.println("Ticket Id:"+B.Bookingid + "Name:"+B.name + "Age:"+B.age);
		}
	    }
	    else{
	        System.out.println("No Rac Ticket Available");
	    }
	}

	public void Wshow() {
	    if(WaitingT.size()>0)
	    {
        for(BookingTickets B:WaitingT) {
			System.out.println("Ticket Id:"+B.Bookingid + "Name:"+B.name + "Age:"+B.age);
		}
	    }
	    else{
	        System.out.println("No Waiting List Tickets Available.");
	    }
	}
	BookingTickets rem =null;
	BookingTickets rem1=null;
	public void Cancel(int n){
	    for(BookingTickets B:store) {
			if(B.Bookingid==n){
			    rem=B;
			    break;
			}
		}
		store.remove(rem);
		capacity++;
		if(RacT.size()>0){
		    for(BookingTickets B:RacT) {
			   rem1=B;
			   break;
		}
		store.add(rem1);
		RacT.remove(rem1);
		Rac++;
		capacity--;
		BookingTickets rem2=null;
		if(WaitingT.size()>0){
		    for(BookingTickets B:WaitingT) {
			   rem2=B;
			   break;
		}
	}
	 RacT.add(rem2);
	 Rac--;
	 WaitingT.remove(rem2);
	 Waiting++;
	}
}
}
class Main {
	public static void main(String args[]) {
		Scanner sc =new Scanner(System.in);
		BookingTickets bt = new BookingTickets();
		while(true) {
		    System.out.println("1.Book A Ticket");
		    System.out.println("2.Print A Ticket");
		    System.out.println("3.Print A RAC Ticket");
		    System.out.println("4.Print A Waiting List Ticket");
		    System.out.println("5.Cancellation.");
		    System.out.println("6.Exit");
			int c =sc.nextInt();
			switch(c) {
			case 1:
				bt.Book();
				break;
			case 2:
				bt.PrintT();
				break;
			case 3:
			    bt.RShow();
			    break;
			case 4:
			    bt.Wshow();
			    break;
			case 5:
			    System.out.println("Enter Ticket Number:");
			    int TicketNumber=sc.nextInt();
			    bt.Cancel(TicketNumber);
			    break;
			case 6:
			    return;
		}
		}
	}
}


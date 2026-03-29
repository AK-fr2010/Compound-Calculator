# Compound-Calculator
It calculates the Compound Interest You will get in a Stock .

    import java.time.Year;
    import java.util.Scanner;
     public class Main {
      public static void main(String[]args){
        Scanner scanner = new Scanner(System.in);

       double Principal ;
       double rate ;
       int timeCompounded ;
       int Years ;
       double amount ;

        System.out.print("Hello User , Enter the Principal amount of the Compound Interest :$");
        Principal = scanner.nextDouble();

        System.out.print("Enter the Rate of Interest (Per year) : ");
        rate = scanner.nextDouble() / 100 ;

        System.out.print("Enter the Time that the Money has compounded ( In a year) : ");
        timeCompounded = scanner.nextInt();

        System.out.print("Enter the Year for which you want the money too compound : ");
        Years = scanner.nextInt();

        amount = Principal * Math.pow(1 + rate/timeCompounded , timeCompounded * Years);

        System.out.printf("From the Compound Interest Formula ; In %d years , We will have $%.1f in Compound Interest ." , Years , amount);

        scanner.close();
    }
}

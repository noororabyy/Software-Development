import auth.AuthService;
import java.util.Scanner;
import storage.DataStore;

public class Main {
    public static void main(String[] args) {
        AuthService auth = new AuthService(new DataStore());
        Scanner in = new Scanner(System.in);

        System.out.print("New username: ");
        String name = in.nextLine();
        System.out.print("New password: ");
        String password = in.nextLine();

        System.out.println(auth.register(name, password) ? "Registered" : "Invalid input");
        System.out.println(auth.login(name, password) ? "Login OK" : "Login failed");
    }
}

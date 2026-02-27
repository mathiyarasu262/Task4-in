import java.util.Scanner;
import java.net.HttpURLConnection;
import java.net.URL;
import java.util.Scanner;

public class CurrencyConverter {
    public static void main(String[] args) throws Exception {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter base currency (ex: USD): ");
        String base = sc.nextLine().toUpperCase();

        System.out.print("Enter target currency (ex: INR): ");
        String target = sc.nextLine().toUpperCase();

        System.out.print("Enter amount: ");
        double amount = sc.nextDouble();

        String link = "https://api.exchangerate-api.com/v4/latest/" + base;
        URL url = new URL(link);
        HttpURLConnection con = (HttpURLConnection) url.openConnection();
        con.setRequestMethod("GET");

        Scanner input = new Scanner(url.openStream());
        StringBuilder data = new StringBuilder();

        while (input.hasNext()) {
            data.append(input.nextLine());
        }

        String json = data.toString();
        String search = "\"" + target + "\":";
        int index = json.indexOf(search) + search.length();
        int end = json.indexOf(",", index);
        double rate = Double.parseDouble(json.substring(index, end));

        double result = amount * rate;

        System.out.println("Converted Amount: " + result + " " + target);
    }
}

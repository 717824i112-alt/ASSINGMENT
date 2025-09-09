import java.time.LocalDate;
import java.util.*;

public class BillingAppMain {

    // ----- Plan Class -----
    static class Plan {
        protected String planId;
        protected String name;
        protected double monthlyPrice;
        protected List<String> features;
        protected int trialDays;

        public Plan(String planId, String name, double monthlyPrice, List<String> features, int trialDays) {
            this.planId = planId;
            this.name = name;
            this.monthlyPrice = monthlyPrice;
            this.features = features;
            this.trialDays = trialDays;
        }

        public double computeAmount() {
            return monthlyPrice;
        }

        public String getPlanId() { return planId; }
        public String getName() { return name; }
        public double getMonthlyPrice() { return monthlyPrice; }
        public List<String> getFeatures() { return features; }
        public int getTrialDays() { return trialDays; }

        public void setMonthlyPrice(double price) { this.monthlyPrice = price; }
        public void setFeatures(List<String> features) { this.features = features; }
        public void setTrialDays(int trialDays) { this.trialDays = trialDays; }
    }

    // ----- MonthlyPlan -----
    static class MonthlyPlan extends Plan {
        public MonthlyPlan(String planId, String name, double monthlyPrice, List<String> features, int trialDays) {
            super(planId, name, monthlyPrice, features, trialDays);
        }

        @Override
        public double computeAmount() {
            return monthlyPrice;
        }
    }

    // ----- AnnualPlan -----
    static class AnnualPlan extends Plan {
        public AnnualPlan(String planId, String name, double monthlyPrice, List<String> features, int trialDays) {
            super(planId, name, monthlyPrice, features, trialDays);
        }

        @Override
        public double computeAmount() {
            return monthlyPrice * 12 * 0.9; // 10% discount for annual
        }
    }

    // ----- Subscriber -----
    static class Subscriber {
        private String id;
        private String name;
        private String email;
        private Plan currentPlan;
        private String status; // Active, Inactive

        public Subscriber(String id, String name, String email, Plan currentPlan) {
            this.id = id;
            this.name = name;
            this.email = email;
            this.currentPlan = currentPlan;
            this.status = "Active";
        }

        public void subscribe(Plan plan) {
            this.currentPlan = plan;
            this.status = "Active";
        }

        public void changePlan(Plan newPlan) {
            this.currentPlan = newPlan;
            System.out.println(name + " changed to plan: " + newPlan.getName());
        }

        public void deactivate() { this.status = "Inactive"; }
        public void activate() { this.status = "Active"; }

        public String getId() { return id; }
        public String getName() { return name; }
        public String getEmail() { return email; }
        public Plan getCurrentPlan() { return currentPlan; }
        public String getStatus() { return status; }
    }

    // ----- Invoice -----
    static class Invoice {
        private static int counter = 1001;
        private String invoiceNo;
        private String subscriberId;
        private double amount;
        private LocalDate dueDate;
        private String state; // Unpaid, Paid, Overdue

        public Invoice(String subscriberId, double amount) {
            this.invoiceNo = "INV" + (counter++);
            this.subscriberId = subscriberId;
            this.amount = amount;
            this.dueDate = LocalDate.now().plusDays(7);
            this.state = "Unpaid";
        }

        public String getInvoiceNo() { return invoiceNo; }
        public String getSubscriberId() { return subscriberId; }
        public double getAmount() { return amount; }
        public LocalDate getDueDate() { return dueDate; }
        public String getState() { return state; }

        public void markPaid() { this.state = "Paid"; }

        public void checkOverdue() {
            if ("Unpaid".equals(state) && LocalDate.now().isAfter(dueDate)) {
                state = "Overdue";
            }
        }

        public void display() {
            System.out.println(invoiceNo + " | Sub: " + subscriberId +
                    " | Amount: $" + amount + " | Due: " + dueDate +
                    " | State: " + state);
        }
    }

    // ----- BillingService -----
    static class BillingService {
        private List<Invoice> invoices = new ArrayList<>();
        private Map<String, Invoice> invoiceMap = new HashMap<>();
        private double totalRevenue = 0;

        // Method Overloading
        public Invoice generateInvoice(Subscriber sub) {
            return generateInvoice(sub, false);
        }

        public Invoice generateInvoice(Subscriber sub, boolean proration) {
            double amount = sub.getCurrentPlan().computeAmount();
            if (proration) {
                amount *= 0.5;
            }
            Invoice invoice = new Invoice(sub.getId(), amount);
            invoices.add(invoice);
            invoiceMap.put(invoice.getInvoiceNo(), invoice);
            System.out.println("Invoice generated: " + invoice.getInvoiceNo() + " for " + sub.getName());
            return invoice;
        }

        public void recordPayment(String invoiceNo, double amount) {
            Invoice inv = invoiceMap.get(invoiceNo);
            if (inv != null && "Unpaid".equals(inv.getState())) {
                if (amount >= inv.getAmount()) {
                    inv.markPaid();
                    totalRevenue += inv.getAmount();
                    System.out.println("Payment successful for " + invoiceNo);
                } else {
                    totalRevenue += amount;
                    System.out.println("Partial payment received for " + invoiceNo);
                }
            } else {
                System.out.println("Invoice not found or already paid.");
            }
        }

        public void showAllInvoices() {
            System.out.println("\n--- All Invoices ---");
            for (Invoice inv : invoices) {
                inv.checkOverdue();
                inv.display();
            }
        }

        public void showOverdueInvoices() {
            System.out.println("\n--- Overdue Invoices ---");
            for (Invoice inv : invoices) {
                inv.checkOverdue();
                if ("Overdue".equals(inv.getState())) {
                    inv.display();
                }
            }
        }

        public void showRevenueReport() {
            System.out.println("\n--- Revenue Report ---");
            System.out.println("Total Revenue: $" + totalRevenue);
        }
    }

    // ----- MAIN -----
    public static void main(String[] args) {
        // Create sample features
        List<String> features = Arrays.asList("API Access", "Analytics", "Support");

        // Create Plans (Polymorphism: storing as Plan)
        Plan monthlyPlan = new MonthlyPlan("P001", "Basic Monthly", 15.0, features, 7);
        Plan annualPlan = new AnnualPlan("P002", "Pro Annual", 15.0, features, 14); // same monthly rate, 10% off annually

        // Create Subscribers
        Subscriber alice = new Subscriber("S001", "Alice", "alice@example.com", monthlyPlan);
        Subscriber bob = new Subscriber("S002", "Bob", "bob@example.com", annualPlan);

        // Billing Service
        BillingService billingService = new BillingService();

        // Generate Invoices
        Invoice inv1 = billingService.generateInvoice(alice);
        Invoice inv2 = billingService.generateInvoice(bob, true); // proration

        // Record Payments
        billingService.recordPayment(inv1.getInvoiceNo(), inv1.getAmount()); // full
        billingService.recordPayment(inv2.getInvoiceNo(), 50); // partial

        // Change Plan
        alice.changePlan(annualPlan);
        Invoice inv3 = billingService.generateInvoice(alice);

        // Reports
        billingService.showAllInvoices();
        billingService.showOverdueInvoices();
        billingService.showRevenueReport();
    }
}

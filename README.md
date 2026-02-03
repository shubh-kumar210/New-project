import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class FancyAgeEligibility {

    static Timer typingTimer;

    public static void main(String[] args) {
        JFrame frame = new JFrame("Age Eligibility Checker");
        frame.setSize(500, 400);
        frame.setLayout(null);
        frame.getContentPane().setBackground(new Color(25, 25, 112));
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        Font headingFont = new Font("Arial", Font.BOLD, 20);
        Font labelFont = new Font("Arial", Font.PLAIN, 15);

        JLabel heading = new JLabel("Check if you're eligible to vote!");
        heading.setForeground(Color.CYAN);
        heading.setFont(headingFont);
        heading.setBounds(60, 20, 400, 30);
        frame.add(heading);

        JLabel monthLabel = new JLabel("Birth Month (1-12):");
        monthLabel.setForeground(Color.WHITE);
        monthLabel.setFont(labelFont);
        monthLabel.setBounds(50, 80, 150, 25);
        JTextField monthField = new JTextField();
        monthField.setBounds(220, 80, 100, 25);

        JLabel yearLabel = new JLabel("Birth Year:");
        yearLabel.setForeground(Color.WHITE);
        yearLabel.setFont(labelFont);
        yearLabel.setBounds(50, 120, 150, 25);
        JTextField yearField = new JTextField();
        yearField.setBounds(220, 120, 100, 25);

        JButton checkButton = new JButton("Check Now");
        checkButton.setBounds(150, 170, 150, 35);
        checkButton.setBackground(Color.CYAN);
        checkButton.setFocusPainted(false);

        JTextArea resultArea = new JTextArea();
        resultArea.setBounds(40, 230, 400, 100);
        resultArea.setBackground(new Color(240, 255, 255));
        resultArea.setFont(new Font("Monospaced", Font.PLAIN, 14));
        resultArea.setEditable(false);

        checkButton.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                try {
                    int mo = Integer.parseInt(monthField.getText().trim());
                    int yr = Integer.parseInt(yearField.getText().trim());

                    if (mo < 1 || mo > 12 || yr > 2025) {
                        resultArea.setText("Invalid input! Please check again.");
                        return;
                    }

                    int currentMonth = 8, currentYear = 2025;
                    int monthsNow = currentYear * 12 + currentMonth;
                    int monthsBirth = yr * 12 + mo;
                    int ageMonths = monthsNow - monthsBirth;

                    int year = ageMonths / 12;
                    int month = ageMonths % 12;

                    String result;
                    if (year < 18) {
                        int left = 216 - ageMonths;
                        result = "Age: " + year + " years & " + month + " months\n";
                        result += "You are NOT eligible yet.\n";
                        result += left + " months remaining.";
                    } else {
                        result = "Age: " + year + " years & " + month + " months\n";
                        result += "You ARE eligible to vote and drive!";
                    }

                    resultArea.setText("");
                    // Typing animation
                    if (typingTimer != null && typingTimer.isRunning()) typingTimer.stop();
                    final String animatedText = result;
                    final int[] index = {0};

                    typingTimer = new Timer(30, new ActionListener() {
                        public void actionPerformed(ActionEvent e) {
                            if (index[0] < animatedText.length()) {
                                resultArea.append(String.valueOf(animatedText.charAt(index[0])));
                                index[0]++;
                            } else {
                                typingTimer.stop();
                            }
                        }
                    });
                    typingTimer.start();

                } catch (Exception ex) {
                    resultArea.setText("Please enter valid numbers only!");
                }
            }
        });

        frame.add(monthLabel);
        frame.add(monthField);
        frame.add(yearLabel);
        frame.add(yearField);
        frame.add(checkButton);
        frame.add(resultArea);

        frame.setVisible(true);
    }
}

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.text.SimpleDateFormat;
import java.util.Date;

public class DigitalClockWithAlarm extends JFrame {

    private JLabel clockLabel;
    private JTextField alarmField;
    private JButton setAlarmButton;
    private String alarmTime = "";

    public DigitalClockWithAlarm() {

        setTitle("Digital Clock with Alarm");
        setSize(450, 250);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);
        setLayout(new FlowLayout());

        JLabel heading = new JLabel("DIGITAL CLOCK WITH ALARM");
        heading.setFont(new Font("Arial", Font.BOLD, 20));

        clockLabel = new JLabel();
        clockLabel.setFont(new Font("Arial", Font.BOLD, 35));
        clockLabel.setForeground(Color.BLUE);

        JLabel alarmLabel = new JLabel("Set Alarm (HH:mm:ss):");

        alarmField = new JTextField(10);

        setAlarmButton = new JButton("Set Alarm");

        add(heading);
        add(clockLabel);
        add(alarmLabel);
        add(alarmField);
        add(setAlarmButton);

        Timer timer = new Timer(1000, new ActionListener() {
            public void actionPerformed(ActionEvent e) {

                String currentTime =
                        new SimpleDateFormat("HH:mm:ss").format(new Date());

                clockLabel.setText(currentTime);

                if (!alarmTime.isEmpty() && currentTime.equals(alarmTime)) {
                    JOptionPane.showMessageDialog(
                            null,
                            "⏰ Alarm Time Reached!",
                            "Alarm",
                            JOptionPane.INFORMATION_MESSAGE
                    );
                    alarmTime = "";
                }
            }
        });

        timer.start();

        setAlarmButton.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                alarmTime = alarmField.getText().trim();

                if (alarmTime.matches("\\d{2}:\\d{2}:\\d{2}")) {
                    JOptionPane.showMessageDialog(
                            null,
                            "Alarm Set for " + alarmTime
                    );
                } else {
                    JOptionPane.showMessageDialog(
                            null,
                            "Invalid Format! Use HH:mm:ss"
                    );
                }
            }
        });

        setVisible(true);
    }

    public static void main(String[] args) {
        new DigitalClockWithAlarm();
    }
}

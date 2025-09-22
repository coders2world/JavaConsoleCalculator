import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import javax.swing.*;

public class CalculatorApp extends JFrame implements ActionListener {
    private JTextField display;
    private String currentInput = "";
    private String operator = "";
    private double firstNumber = 0;
    private boolean operatorClicked = false;
    private boolean equalClicked = false;
    
    // Button references
    private JButton[] numberButtons = new JButton[10];
    private JButton[] operatorButtons = new JButton[9]; // increased from 8 → 9
    private JButton addButton, subButton, mulButton, divButton;
    private JButton equalButton, clearButton, deleteButton, decimalButton;
    private JButton moduloButton; // NEW

    public CalculatorApp() {
        initializeComponents();
        setupLayout();
        setWindowProperties();
    }
    
    private void initializeComponents() {
        // Create display
        display = new JTextField();
        display.setFont(new Font("Arial", Font.BOLD, 24));
        display.setHorizontalAlignment(JTextField.RIGHT);
        display.setEditable(false);
        display.setText("0");
        display.setBackground(Color.WHITE);
        display.setBorder(BorderFactory.createLoweredBevelBorder());
        
        // Create number buttons (0-9)
        for (int i = 0; i < 10; i++) {
            numberButtons[i] = new JButton(String.valueOf(i));
            numberButtons[i].setFont(new Font("Arial", Font.BOLD, 18));
            numberButtons[i].setFocusable(false);
            numberButtons[i].addActionListener(this);
            numberButtons[i].setBackground(new Color(240, 240, 240));
            numberButtons[i].setBorder(BorderFactory.createRaisedBevelBorder());
        }
        
        // Create operator buttons
        addButton = new JButton("+");
        subButton = new JButton("-");
        mulButton = new JButton("*");
        divButton = new JButton("÷");
        equalButton = new JButton("=");
        clearButton = new JButton("C");
        deleteButton = new JButton("X");
        decimalButton = new JButton(".");
        moduloButton = new JButton("%"); // NEW

        operatorButtons[0] = addButton;
        operatorButtons[1] = subButton;
        operatorButtons[2] = mulButton;
        operatorButtons[3] = divButton;
        operatorButtons[4] = equalButton;
        operatorButtons[5] = clearButton;
        operatorButtons[6] = deleteButton;
        operatorButtons[7] = decimalButton;
        operatorButtons[8] = moduloButton; // NEW

        // Style operator buttons
        for (JButton button : operatorButtons) {
            button.setFont(new Font("Arial", Font.BOLD, 18));
            button.setFocusable(false);
            button.addActionListener(this);
            button.setBorder(BorderFactory.createRaisedBevelBorder());
        }
        
        // Special styling for different button types
        addButton.setBackground(new Color(255, 165, 0));
        subButton.setBackground(new Color(255, 165, 0));
        mulButton.setBackground(new Color(255, 165, 0));
        divButton.setBackground(new Color(255, 165, 0));
        moduloButton.setBackground(new Color(255, 165, 0)); // NEW
        equalButton.setBackground(new Color(255, 150, 0));
        equalButton.setForeground(Color.BLACK);
        clearButton.setBackground(new Color(255, 150, 0));
        clearButton.setForeground(Color.BLACK);
        deleteButton.setBackground(new Color(255, 200, 100));
        decimalButton.setBackground(new Color(240, 240, 240));
    }
    
    private void setupLayout() {
        setLayout(new BorderLayout(5, 5));
        
        // Display panel
        JPanel displayPanel = new JPanel(new BorderLayout());
        displayPanel.setBorder(BorderFactory.createEmptyBorder(10, 10, 5, 10));
        displayPanel.add(display, BorderLayout.CENTER);
        
        // Button panel with grid layout
        JPanel buttonPanel = new JPanel(new GridBagLayout());
        buttonPanel.setBorder(BorderFactory.createEmptyBorder(5, 10, 10, 10));
        GridBagConstraints gbc = new GridBagConstraints();
        gbc.fill = GridBagConstraints.BOTH;
        gbc.insets = new Insets(3, 3, 3, 3);
        
        // Row 1: Clear, Delete, Modulo, Divide
        gbc.gridx = 0; gbc.gridy = 0; gbc.weightx = 1; gbc.weighty = 1;
        buttonPanel.add(clearButton, gbc);
        gbc.gridx = 1;
        buttonPanel.add(deleteButton, gbc);
        gbc.gridx = 2;
        buttonPanel.add(moduloButton, gbc); // NEW
        gbc.gridx = 3;
        buttonPanel.add(divButton, gbc);
        
        // Row 2: 7, 8, 9, Multiply
        gbc.gridx = 0; gbc.gridy = 1;
        buttonPanel.add(numberButtons[7], gbc);
        gbc.gridx = 1;
        buttonPanel.add(numberButtons[8], gbc);
        gbc.gridx = 2;
        buttonPanel.add(numberButtons[9], gbc);
        gbc.gridx = 3;
        buttonPanel.add(mulButton, gbc);
        
        // Row 3: 4, 5, 6, Subtract
        gbc.gridx = 0; gbc.gridy = 2;
        buttonPanel.add(numberButtons[4], gbc);
        gbc.gridx = 1;
        buttonPanel.add(numberButtons[5], gbc);
        gbc.gridx = 2;
        buttonPanel.add(numberButtons[6], gbc);
        gbc.gridx = 3;
        buttonPanel.add(subButton, gbc);
        
        // Row 4: 1, 2, 3, Add
        gbc.gridx = 0; gbc.gridy = 3;
        buttonPanel.add(numberButtons[1], gbc);
        gbc.gridx = 1;
        buttonPanel.add(numberButtons[2], gbc);
        gbc.gridx = 2;
        buttonPanel.add(numberButtons[3], gbc);
        gbc.gridx = 3;
        buttonPanel.add(addButton, gbc);
        
        // Row 5: 0 (spans 2 columns), Decimal, Equal
        gbc.gridx = 0; gbc.gridy = 4; gbc.gridwidth = 2;
        buttonPanel.add(numberButtons[0], gbc);
        gbc.gridx = 2; gbc.gridwidth = 1;
        buttonPanel.add(decimalButton, gbc);
        gbc.gridx = 3;
        buttonPanel.add(equalButton, gbc);
        
        add(displayPanel, BorderLayout.NORTH);
        add(buttonPanel, BorderLayout.CENTER);
    }
    
    private void setWindowProperties() {
        setTitle("Calculator");
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setSize(350, 450);
        setLocationRelativeTo(null);
        setResizable(false);
        
        // Set application icon (optional)
        try {
            setIconImage(Toolkit.getDefaultToolkit().createImage("calculator_icon.png"));
        } catch (Exception e) {
            // Icon not found, continue without it
        }
    }
    
    @Override
    public void actionPerformed(ActionEvent e) {
        // Handle number buttons (0-9)
        for (int i = 0; i < 10; i++) {
            if (e.getSource() == numberButtons[i]) {
                handleNumberInput(String.valueOf(i));
                return;
            }
        }
        
        // Handle decimal point
        if (e.getSource() == decimalButton) {
            handleDecimalInput();
        }
        // Handle operators
        else if (e.getSource() == addButton) {
            handleOperator("+");
        }
        else if (e.getSource() == subButton) {
            handleOperator("-");
        }
        else if (e.getSource() == mulButton) {
            handleOperator("*");
        }
        else if (e.getSource() == divButton) {
            handleOperator("/");
        }
        else if (e.getSource() == moduloButton) { // NEW
            handleOperator("%");
        }
        // Handle equals
        else if (e.getSource() == equalButton) {
            handleEquals();
        }
        // Handle clear
        else if (e.getSource() == clearButton) {
            handleClear();
        }
        // Handle delete
        else if (e.getSource() == deleteButton) {
            handleDelete();
        }
    }
    
    private void handleNumberInput(String number) {
        if (equalClicked) {
            currentInput = "";
            equalClicked = false;
        }
        
        if (operatorClicked) {
            currentInput = "";
            operatorClicked = false;
        }
        
        if (currentInput.equals("0")) {
            currentInput = number;
        } else {
            currentInput += number;
        }
        
        display.setText(currentInput);
    }
    
    private void handleDecimalInput() {
        if (equalClicked) {
            currentInput = "0";
            equalClicked = false;
        }
        
        if (operatorClicked) {
            currentInput = "0";
            operatorClicked = false;
        }
        
        if (currentInput.isEmpty()) {
            currentInput = "0";
        }
        
        if (!currentInput.contains(".")) {
            currentInput += ".";
            display.setText(currentInput);
        }
    }
    
    private void handleOperator(String op) {
        if (!currentInput.isEmpty() && !operatorClicked) {
            if (!operator.isEmpty()) {
                calculate();
            } else {
                firstNumber = Double.parseDouble(currentInput);
            }
        }
        
        operator = op;
        operatorClicked = true;
        equalClicked = false;
    }
    
    private void handleEquals() {
        if (!operator.isEmpty() && !currentInput.isEmpty() && !operatorClicked) {
            calculate();
            operator = "";
            equalClicked = true;
        }
    }
    
    private void calculate() {
        try {
            double secondNumber = Double.parseDouble(currentInput);
            double result = 0;
            
            switch (operator) {
                case "+":
                    result = firstNumber + secondNumber;
                    break;
                case "-":
                    result = firstNumber - secondNumber;
                    break;
                case "*":
                    result = firstNumber * secondNumber;
                    break;
                case "/":
                    if (secondNumber == 0) {
                        display.setText("Error: Divide by 0");
                        currentInput = "";
                        operator = "";
                        return;
                    }
                    result = firstNumber / secondNumber;
                    break;
                case "%": // NEW
                    if (secondNumber == 0) {
                        display.setText("Error: Modulo by 0");
                        currentInput = "";
                        operator = "";
                        return;
                    }
                    result = firstNumber % secondNumber;
                    break;
            }
            
            // Format result to remove unnecessary decimal places
            if (result == (long) result) {
                currentInput = String.valueOf((long) result);
            } else {
                currentInput = String.format("%.10g", result);
            }
            
            display.setText(currentInput);
            firstNumber = result;
            
        } catch (NumberFormatException e) {
            display.setText("Error");
            currentInput = "";
            operator = "";
        }
    }
    
    private void handleClear() {
        currentInput = "";
        operator = "";
        firstNumber = 0;
        operatorClicked = false;
        equalClicked = false;
        display.setText("0");
    }
    
    private void handleDelete() {
        if (!currentInput.isEmpty() && !operatorClicked && !equalClicked) {
            currentInput = currentInput.substring(0, currentInput.length() - 1);
            if (currentInput.isEmpty()) {
                currentInput = "0";
            }
            display.setText(currentInput);
        }
    }
    
    public static void main(String[] args) {
        // Set look and feel to system default
        try {
            UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
        } catch (Exception e) {
            // Use default look and feel
        }
        
        // Create and show the calculator
        SwingUtilities.invokeLater(() -> {
            new CalculatorApp().setVisible(true);
        });
    }
}

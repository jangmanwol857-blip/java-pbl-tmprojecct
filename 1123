import javax.swing.*;
import javax.swing.border.TitledBorder;
import java.awt.*;
import java.util.ArrayList;
import java.util.List;
import java.util.Random;

// 메뉴 클래스
class Menu {
    String name;
    String category;
    int price;
    int cookingTime;
    int realTimeWaitingCount;

    public Menu(String name, String category, int price,
                int cookingTime, int realTimeWaitingCount) {
        this.name = name;
        this.category = category;
        this.price = price;
        this.cookingTime = cookingTime;
        this.realTimeWaitingCount = realTimeWaitingCount;
    }
}

// 식당 정보 클래스
class CafeteriaInfo {
    String id;
    String name;
    int congestionWeight;
    List<Menu> menus;

    JLabel lblStatus;
    JLabel lblWait;
    JLabel lblTime;

    public CafeteriaInfo(String id, String name, int congestionWeight) {
        this.id = id;
        this.name = name;
        this.congestionWeight = congestionWeight;
        this.menus = new ArrayList<>();
    }

    public void addMenu(Menu m) {
        menus.add(m);
    }

    public int getTotalWaitingOrders() {
        int total = 0;

        for (Menu m : menus) {
            total += m.realTimeWaitingCount;
        }

        return total;
    }

    public int getEstimatedTime() {
        return (getTotalWaitingOrders() * 3) + congestionWeight;
    }

    public String getCongestionLevel() {
        int time = getEstimatedTime();

        if (time < 10) {
            return "여유 (< 10분)";
        } else if (time < 20) {
            return "보통 (10~20분)";
        } else {
            return "혼잡 (20분 이상)";
        }
    }
}

// 메인 GUI 클래스
public class CafeteriaStatusGUI extends JFrame {

    private List<CafeteriaInfo> cafeterias;
    private JLabel lblCalledNumber;
    private final Random random = new Random();

    public CafeteriaStatusGUI() {

        setTitle("선문대학교 학식 웹오더 및 실시간 대기 현황");
        setSize(1020, 620);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);
        setLayout(new BorderLayout(10, 10));

        initCafeteriaData();

        // 상단 제목
        JLabel lblTitle = new JLabel(
                "선문대학교 학식 실시간 혼잡도 및 메뉴별 대기 오더 시스템",
                JLabel.CENTER
        );

        lblTitle.setFont(new Font("SansSerif", Font.BOLD, 22));
        lblTitle.setBorder(
                BorderFactory.createEmptyBorder(15, 0, 10, 0)
        );

        add(lblTitle, BorderLayout.NORTH);

        // 중앙 식당 카드
        JPanel panelCenter = new JPanel(
                new GridLayout(1, 3, 15, 0)
        );

        panelCenter.setBorder(
                BorderFactory.createEmptyBorder(10, 15, 10, 15)
        );

        for (CafeteriaInfo c : cafeterias) {
            panelCenter.add(createCafeteriaCard(c));
        }

        add(panelCenter, BorderLayout.CENTER);

        // 하단 DID 전광판
        JPanel panelSouth = new JPanel(new BorderLayout());

        panelSouth.setBorder(
                BorderFactory.createEmptyBorder(0, 15, 15, 15)
        );

        JPanel panelDID = new JPanel(
                new FlowLayout(FlowLayout.CENTER, 20, 10)
        );

        panelDID.setBorder(
                BorderFactory.createTitledBorder(
                        BorderFactory.createLineBorder(Color.BLUE, 2),
                        "현장 호출 전광판 (DID)",
                        TitledBorder.LEFT,
                        TitledBorder.TOP,
                        new Font("SansSerif", Font.BOLD, 14),
                        Color.BLUE
                )
        );

        JLabel lblCallTitle = new JLabel("현재 호출 번호:");
        lblCallTitle.setFont(new Font("SansSerif", Font.BOLD, 18));

        lblCalledNumber = new JLabel("105 번");
        lblCalledNumber.setFont(new Font("SansSerif", Font.BOLD, 28));
        lblCalledNumber.setForeground(new Color(200, 0, 0));

        panelDID.add(lblCallTitle);
        panelDID.add(lblCalledNumber);

        panelSouth.add(panelDID, BorderLayout.CENTER);
        add(panelSouth, BorderLayout.SOUTH);

        // 5초마다 자동 갱신
        javax.swing.Timer timer = new javax.swing.Timer(
                5000,
                e -> updateSimulation()
        );

        timer.start();

        setVisible(true);
    }

    // 식당 및 메뉴 데이터 초기화
    private void initCafeteriaData() {

        cafeterias = new ArrayList<>();

        // A식당
        CafeteriaInfo restA =
                new CafeteriaInfo("A", "A식당 (학생회관)", 3);

        restA.addMenu(
                new Menu("제육볶음정식", "한식", 7000, 5, 6)
        );

        restA.addMenu(
                new Menu("치즈돈까스", "양식", 8000, 6, 4)
        );

        restA.addMenu(
                new Menu("가끼우동", "일식", 6000, 4, 3)
        );

        cafeterias.add(restA);

        // B식당
        CafeteriaInfo restB =
                new CafeteriaInfo("B", "B식당 (오렌지 식당)", 0);

        restB.addMenu(
                new Menu("소고기된장찌개", "한식", 6500, 5, 2)
        );

        restB.addMenu(
                new Menu("까르보나라 파스타", "양식", 8500, 7, 1)
        );

        restB.addMenu(
                new Menu("규동(소고기덮밥)", "일식", 7500, 5, 2)
        );

        cafeterias.add(restB);

        // C식당
        CafeteriaInfo restC =
                new CafeteriaInfo("C", "C식당 (교직원 식당)", 1);

        restC.addMenu(
                new Menu("뚝배기불고기", "한식", 7500, 5, 3)
        );

        restC.addMenu(
                new Menu("토마토오븐스파게티", "양식", 8000, 6, 3)
        );

        restC.addMenu(
                new Menu("모듬초밥세트", "일식", 9000, 6, 2)
        );

        cafeterias.add(restC);
    }

    // 식당 카드 생성
    private JPanel createCafeteriaCard(CafeteriaInfo c) {

        JPanel card = new JPanel();

        card.setLayout(
                new BoxLayout(card, BoxLayout.Y_AXIS)
        );

        card.setBorder(
                BorderFactory.createCompoundBorder(
                        BorderFactory.createLineBorder(Color.LIGHT_GRAY),
                        BorderFactory.createEmptyBorder(15, 15, 15, 15)
                )
        );

        card.setBackground(Color.WHITE);

        JLabel lblName = new JLabel(c.name);
        lblName.setFont(new Font("SansSerif", Font.BOLD, 16));
        lblName.setAlignmentX(Component.CENTER_ALIGNMENT);

        c.lblStatus = new JLabel(c.getCongestionLevel());
        c.lblStatus.setFont(new Font("SansSerif", Font.BOLD, 15));
        c.lblStatus.setAlignmentX(Component.CENTER_ALIGNMENT);

        updateStatusColor(c.lblStatus, c.getCongestionLevel());

        c.lblWait = new JLabel(
                "총 대기 인원: " +
                (c.getTotalWaitingOrders() * 4) + "명"
        );

        c.lblWait.setAlignmentX(Component.CENTER_ALIGNMENT);

        c.lblTime = new JLabel(
                "예상 대기: " + c.getEstimatedTime() + "분"
        );

        c.lblTime.setFont(new Font("SansSerif", Font.BOLD, 14));
        c.lblTime.setAlignmentX(Component.CENTER_ALIGNMENT);

        JButton btnOrder = new JButton("메뉴별 실시간 대기 및 주문");

        btnOrder.setAlignmentX(Component.CENTER_ALIGNMENT);
        btnOrder.setFocusPainted(false);
        btnOrder.setBackground(new Color(50, 120, 220));
        btnOrder.setForeground(Color.WHITE);

        btnOrder.addActionListener(e -> openMenuDialog(c));

        card.add(lblName);
        card.add(Box.createVerticalStrut(12));
        card.add(c.lblStatus);
        card.add(Box.createVerticalStrut(8));
        card.add(c.lblWait);
        card.add(Box.createVerticalStrut(4));
        card.add(c.lblTime);
        card.add(Box.createVerticalStrut(15));
        card.add(btnOrder);

        return card;
    }

    // 메뉴 선택 및 주문 창
    private void openMenuDialog(CafeteriaInfo c) {

        JDialog dialog = new JDialog(
                this,
                c.name + " - 메뉴별 실시간 대기 현황",
                true
        );

        dialog.setSize(500, 450);
        dialog.setLocationRelativeTo(this);
        dialog.setLayout(new BorderLayout(10, 10));

        JPanel panelMenu = new JPanel();

        panelMenu.setLayout(
                new BoxLayout(panelMenu, BoxLayout.Y_AXIS)
        );

        panelMenu.setBorder(
                BorderFactory.createEmptyBorder(15, 15, 15, 15)
        );

        JLabel lblHeader = new JLabel(
                "메뉴별 실시간 대기 현황"
        );

        lblHeader.setFont(new Font("SansSerif", Font.BOLD, 16));

        panelMenu.add(lblHeader);
        panelMenu.add(Box.createVerticalStrut(12));

        ButtonGroup group = new ButtonGroup();

        List<JRadioButton> radioButtons = new ArrayList<>();

        for (Menu m : c.menus) {

            String itemText = String.format(
                    "<html><b>[%s]</b> %s (%d원)<br>" +
                    "<font color='red'>현재 대기 주문: %d건</font>" +
                    " (조리시간 %d분)</html>",
                    m.category,
                    m.name,
                    m.price,
                    m.realTimeWaitingCount,
                    m.cookingTime
            );

            JRadioButton rb = new JRadioButton(itemText);

            rb.setFont(new Font("SansSerif", Font.PLAIN, 12));

            group.add(rb);
            radioButtons.add(rb);

            panelMenu.add(rb);
            panelMenu.add(Box.createVerticalStrut(10));
        }

        if (!radioButtons.isEmpty()) {
            radioButtons.get(0).setSelected(true);
        }

        JScrollPane scrollPane = new JScrollPane(panelMenu);

        dialog.add(scrollPane, BorderLayout.CENTER);

        // 결제 버튼
        JPanel panelBottom = new JPanel(
                new FlowLayout(FlowLayout.RIGHT)
        );

        JButton btnPay = new JButton(
                "원스톱 웹 결제 및 대기표 발급"
        );

        btnPay.setBackground(new Color(40, 160, 60));
        btnPay.setForeground(Color.WHITE);
        btnPay.setFont(new Font("SansSerif", Font.BOLD, 13));

        btnPay.addActionListener(e -> {

            Menu selectedMenu = null;

            for (int i = 0; i < radioButtons.size(); i++) {

                if (radioButtons.get(i).isSelected()) {
                    selectedMenu = c.menus.get(i);
                    break;
                }
            }

            if (selectedMenu != null) {

                // 선택 메뉴 대기 주문 증가
                selectedMenu.realTimeWaitingCount++;

                int waitNum = random.nextInt(90) + 101;

                JOptionPane.showMessageDialog(
                        dialog,
                        String.format(
                                "웹 결제 완료!\n" +
                                "식당: %s\n" +
                                "선택 메뉴: %s (%d원)\n" +
                                "대기 번호: %d번\n" +
                                "알림 전송 시뮬레이션 완료",
                                c.name,
                                selectedMenu.name,
                                selectedMenu.price,
                                waitNum
                        ),
                        "주문 완료",
                        JOptionPane.INFORMATION_MESSAGE
                );

                dialog.dispose();

                // 주문 직후 식당 현황 갱신
                updateCafeteriaDisplay(c);
            }
        });

        panelBottom.add(btnPay);

        dialog.add(panelBottom, BorderLayout.SOUTH);

        dialog.setVisible(true);
    }

    // 혼잡도 색상 변경
    private void updateStatusColor(JLabel lbl, String status) {

        if (status.contains("혼잡")) {
            lbl.setForeground(new Color(220, 50, 50));

        } else if (status.contains("여유")) {
            lbl.setForeground(new Color(40, 160, 60));

        } else {
            lbl.setForeground(new Color(220, 150, 0));
        }
    }

    // 식당 화면 갱신
    private void updateCafeteriaDisplay(CafeteriaInfo c) {

        c.lblWait.setText(
                "총 대기 인원: " +
                (c.getTotalWaitingOrders() * 4) + "명"
        );

        c.lblTime.setText(
                "예상 대기: " + c.getEstimatedTime() + "분"
        );

        String lvl = c.getCongestionLevel();

        c.lblStatus.setText(lvl);

        updateStatusColor(c.lblStatus, lvl);
    }

    // 실시간 시뮬레이션
    private void updateSimulation() {

        for (CafeteriaInfo c : cafeterias) {

            for (Menu m : c.menus) {

                int change = random.nextInt(3) - 1;

                m.realTimeWaitingCount = Math.max(
                        1,
                        m.realTimeWaitingCount + change
                );
            }

            updateCafeteriaDisplay(c);
        }
        
        

        // 호출 번호 변경
        int newNum = random.nextInt(50) + 100;

        lblCalledNumber.setText(newNum + " 번");
    }

    // 프로그램 시작
    public static void main(String[] args) {

        SwingUtilities.invokeLater(() -> {
            new CafeteriaStatusGUI();
        });
    }
}

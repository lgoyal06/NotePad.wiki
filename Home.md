Welcome to the NotePad wiki!

---------------------

package com.lalit.notepad;

import java.awt.*;

import javax.swing.*;

import com.lalit.notepad.component.MenuBarBuilder;
import com.lalit.notepad.event.listeners.SaveMenuEventListener;

public class Main {

    public static void main(String[] args) {

        JFrame frame = new JFrame("NotePad");
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        //Create the menu bar.  Make it have a green background.

        JMenuBar greenMenuBar = new MenuBarBuilder(new Color(154, 165, 127), true, new Dimension(200, 20))
                .addMenu("File", true, new Color(54, 165, 127))
                .addMenuItems("New", true, new Color(14, 165, 127))
                .addMenuItems("Open...", true, new Color(14, 165, 127))
                .addMenuItems("Save", true, new Color(14, 165, 127))
                .addMouseListener(new SaveMenuEventListener())
                .addMenuItems("Save As", true, new Color(14, 165, 127))
                .addMenuItems("Page SetUp...", true, new Color(14, 165, 127))
                .addMenuItems("Print", true, new Color(14, 165, 127))
                .addMenuItems("Exit", true, new Color(14, 165, 127))
                .addMenu("Edit", true, new Color(54, 165, 127))
                .addMenuItems("Undo", true, new Color(14, 165, 127))
                .addMenuItems("Cut", true, new Color(14, 165, 127))
                .addMenuItems("Copy", true, new Color(14, 165, 127))
                .addMenuItems("Paste", true, new Color(14, 165, 127))
                .addMenuItems("Delete", true, new Color(14, 165, 127))
                .addMenuItems("Find...", true, new Color(14, 165, 127))
                .addMenuItems("Find Next", true, new Color(14, 165, 127))
                .addMenuItems("Replace...", true, new Color(14, 165, 127))
                .addMenuItems("Go To...", true, new Color(14, 165, 127))
                .addMenuItems("Select All", true, new Color(14, 165, 127))
                .addMenuItems("Time/Date", true, new Color(14, 165, 127))
                .addMenu("Format", true, new Color(54, 165, 127))
                .addMenuItems("Word Wrap", true, new Color(14, 165, 127))
                .addMenuItems("Font...", true, new Color(14, 165, 127))
                .addMenu("View", true, new Color(54, 165, 127))
                .addMenuItems("Status Bar", true, new Color(14, 165, 127))
                .addMenu("Help", true, new Color(54, 165, 127))
                .addMenuItems("View Help", true, new Color(14, 165, 127))
                .addMenuItems("About Notepad", true, new Color(14, 165, 127))
                .build();

        JTextArea textArea = new JTextArea();
        textArea.setOpaque(true);
        textArea.setPreferredSize(new Dimension(200, 180));

        frame.setJMenuBar(greenMenuBar);
        frame.getContentPane().add(textArea, BorderLayout.CENTER);

        frame.pack();
        frame.setVisible(true);
    }
}

-------------------------


package com.lalit.notepad.component;

import java.awt.*;

import javax.swing.*;

public final class MenuBarBuilder {
    private final JMenuBar menuBar;
    private JMenu menu;
    JMenuItem menuItems;

    public MenuBarBuilder(Color rbg, boolean isOpaque, Dimension dimension) {
        JMenuBar menuBar = new JMenuBar();
        menuBar.setOpaque(isOpaque);
        menuBar.setBackground(rbg);
        menuBar.setPreferredSize(dimension);
        this.menuBar = menuBar;
    }

    public MenuBarBuilder addMenu(String name, boolean isVisible, Color rbg) {
        JMenu menu = new JMenu(name);
        menu.setVisible(isVisible);
        menu.setBackground(rbg);
        menuBar.add(menu);
        this.menu = menu;
        return this;
    }

    public MenuBarBuilder addMenuItems(String name, boolean isVisible, Color rbg) {
        JMenuItem menuItems = new JMenuItem(name);
        menuItems.setVisible(isVisible);
        menuItems.setBackground(rbg);
        menu.add(menuItems);
        this.menuItems = menuItems;
        return this;
    }

    public MenuBarBuilder addMouseListener(java.awt.event.MouseListener listener) {
        menuItems.addMouseListener(listener);
        return this;
    }

    public JMenuBar build() {
        return menuBar;
    }
}

--------------------------------

package com.lalit.notepad.event.listeners;

import java.awt.event.MouseEvent;
import java.awt.event.MouseListener;
import javax.swing.JFileChooser;

public class SaveMenuEventListener implements MouseListener {

    public void mouseClicked(MouseEvent e) {
        JFileChooser fileChooser = new JFileChooser();

    }

    /**
     * Invoked when a mouse button has been pressed on a component.
     */
    public void mousePressed(MouseEvent e) {
    }

    /**
     * Invoked when a mouse button has been released on a component.
     */
    public void mouseReleased(MouseEvent e) {
    }

    /**
     * Invoked when the mouse enters a component.
     */
    public void mouseEntered(MouseEvent e) {
    }

    /**
     * Invoked when the mouse exits a component.
     */
    public void mouseExited(MouseEvent e) {
    }
}


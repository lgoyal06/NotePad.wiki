Welcome to the NotePad wiki!

Main.java
-------------
import java.awt.*;

import javax.swing.*;

import com.lalit.notepad.component.MenuBarBuilder;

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
        //Display the window.
        frame.pack();
        frame.setVisible(true);
    }
}

-------------------------


package com.lalit.notepad.component;

import java.awt.*;

import javax.swing.*;

public final class MenuBarBuilder {
    private final JMenuBar bar;
    private JMenu menu;

    public MenuBarBuilder(Color rbg, boolean isOpaque, Dimension dimension) {
        JMenuBar menuBar = new JMenuBar();
        menuBar.setOpaque(isOpaque);
        menuBar.setBackground(rbg);
        menuBar.setPreferredSize(dimension);
        this.bar = menuBar;
    }

    public MenuBarBuilder addMenu(String name, boolean isVisible, Color rbg) {
        JMenu menu = new JMenu(name);
        menu.setVisible(isVisible);
        menu.setBackground(rbg);
        bar.add(menu);
        this.menu = menu;
        return this;
    }

    public MenuBarBuilder addMenuItems(String name, boolean isVisible, Color rbg) {
        JMenuItem menuItems = new JMenuItem(name);
        menuItems.setVisible(isVisible);
        menuItems.setBackground(rbg);
        menu.add(menuItems);
        return this;
    }

    public JMenuBar build() {
        return bar;
    }
}

# Multi-Pane Sync — reviewer test instructions

1. Click the extension toolbar icon.
2. Choose 2 or 3 panes and a layout, optionally enter a start URL, then click **Start session**.
3. The extension creates separate browser windows and shows the in-page pane controls.
4. Scroll one pane; the other enabled panes should follow.
5. Switch **Scroll mode** between Pixel position and Progress %.
6. Test **Minimize**, **Restore layout**, and **Close session** from the popup.
7. A nested `overflow:auto` page can be used to verify that internal scrollers are synchronized as well as normal document scrolling.

No login, paid account, or external service is required.

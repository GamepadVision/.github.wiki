# Gamepad API Button Numbers

The Gamepad API standardizes controller inputs across browsers. Each controller can have a different number of buttons depending on its model. Below is a list of standard button mappings for many controllers, such as Xbox and PlayStation.

1. **Button 0**: A (Cross on PlayStation)
2. **Button 1**: B (Circle on PlayStation)
3. **Button 2**: X (Square on PlayStation)
4. **Button 3**: Y (Triangle on PlayStation)
5. **Button 4**: Left Bumper (L1 on PlayStation)
6. **Button 5**: Right Bumper (R1 on PlayStation)
7. **Button 6**: Left Trigger (L2 on PlayStation)
8. **Button 7**: Right Trigger (R2 on PlayStation)
9. **Button 8**: Back (Select on PlayStation)
10. **Button 9**: Start (Options on PlayStation)
11. **Button 10**: Left Stick (L3 on PlayStation)
12. **Button 11**: Right Stick (R3 on PlayStation)
13. **Button 12**: D-pad Up
14. **Button 13**: D-pad Down
15. **Button 14**: D-pad Left
16. **Button 15**: D-pad Right
17. **Button 16**: Xbox/PlayStation button (Home or PS button)

### Additional Notes
- Some controllers have more buttons, like touchpads or system-specific buttons (e.g., PlayStation's Touchpad button, Share button).
- You can determine the number of buttons on a specific controller using the `gamepad.buttons.length` property, which returns the total number of buttons for the connected gamepad.

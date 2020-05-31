# Next step

## Generate notification
1. The notification **shall** be triggered even when app is closed. (i.e. running in background)
2. The app **shall** check for new coupon once every 24 hours.
3. The app **shall** track coupons via "id" provided via JSON response.
4. The app **shall** only trigger notification for new coupon. (i.e. new coupon "id")

## Coupon page
1. The coupon page **shall** display all the unread coupons in **bold** letters.

![Coupon List Page](https://www.s2smartech.com/my_api/pictures/Coupon%20lists%20page.jpg)

2. There **shall** be a menu button at the end of each coupon list.
3. Clicking the menu button **shall** give user following options:
a. Mark as read
b. Mask as unread
4. If the user click "Mark as read", the badge number **shall** decrement by 1.
5. If the user click "Mark as unread", the badge number **shall** increment by 1.

## Badge
1. The badge **shall** display number of new coupons received.
2. The badge number **shall** decrement once the user open the notification.

## Settings
1. The user **shall** be able to select a notification tone from settings page.

![Coupon List Page](https://www.s2smartech.com/my_api/pictures/Settings%20inside%20drawer.jpg)

# Gravity Forms - OTP Verification — Documentation


## Shortcodes

| Shortcode | Description |
|-----------|-------------|
| `[gravity_otp_user_ip]`<br> | Show current user's detected IP Address |
| `[gravity_otp_popup`<br>&nbsp;&nbsp;id="FORM ID"<br>&nbsp;&nbsp;title="false"<br>&nbsp;&nbsp;ajax="yes"<br>&nbsp;&nbsp;width="450px"<br>&nbsp;&nbsp;class="extra_class html_class"<br>&nbsp;&nbsp;hide_for_logged_in="false"<br>&nbsp;&nbsp;hide_for_logged_out="false"]<br>some content/shortcode on top of form<br>`[/gravity_otp_popup]`<br> | Show a Popup with Gravity Form if user has not submitted that form before |
| `[gravity_otp_popup_forced`<br>&nbsp;&nbsp;id="FORM ID"<br>&nbsp;&nbsp;width="450px"<br>&nbsp;&nbsp;class="extra_class html_class"<br>&nbsp;&nbsp;hide_for_logged_in="false"<br>&nbsp;&nbsp;hide_for_logged_out="false"]<br>some content/shortcode to be shown inside popup<br>`[/gravity_otp_popup_forced]`<br> | Show a Popup with given content in it if user has not submitted Gravity Form before |

---

## Hooks

### gravity-otp-verification/sms-gateways-list (Filter)

Modify the list of SMS Gateways.

```php
add_filter('gravity-otp-verification/sms-gateways-list', function($gateways) {
    // Add or modify gateways
    return $gateways;
});
```

---

### gravity-otp-verification/sms-gateways-help (Action)

Print help note for a given Gateway (`div.hide.help-GATEWAY_ID`).

```php
add_action('gravity-otp-verification/sms-gateways-help', function($gateway_id) {
    echo 'Help for gateway: ' . esc_html($gateway_id);
});
```

---

### gravity-otp-verification/fn-send-sms/$sms_gateway (Filter)

Handle sending SMS using a custom SMS Gateway.

```php
add_filter('gravity-otp-verification/fn-send-sms/my_gateway', function($result, $phone, $otp, $args) {
    // Send SMS logic
    return $result;
}, 10, 4);
```

---

### Host Cronjob Setup

```bash
define('DISABLE_WP_CRON', true);
# Example cron command:
wget --delete-after https://yourdomain.com/wp-cron.php?doing_wp_cron >/dev/null 2>&1
# or
/usr/local/bin/php /home/public_html/wp-cron.php?doing_wp_cron >/dev/null 2>&1
```

---

## Credits

| Library            | Link                                               |
|--------------------|---------------------------------------------------|
| jquery.repeater    | [https://github.com/DubFriend/jquery.repeater](https://github.com/DubFriend/jquery.repeater) |
| jqueryUI.sortable  | [https://jqueryui.com/sortable/](https://jqueryui.com/sortable/) |
| jquery.confirm     | [https://craftpip.github.io/jquery-confirm/](https://craftpip.github.io/jquery-confirm/) |
| select2.js         | [https://select2.org/](https://select2.org/)      |
| datatables.js      | [https://datatables.net/](https://datatables.net/) |
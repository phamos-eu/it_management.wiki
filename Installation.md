# Preconditions
You'll need ERPNext installed as this app has dependencies to ERPNext DocTypes. It will not run on frappe only. Please update your ERPNext to v12 prior to installation of the app IT Management. To install IT Managment you'll need root access to you server.

# Install
Go the the frappe-bench folder and install the app:

`cd frappe-bench`

`bench get-app https://github.com/tueit/it_management.git`

`bench --site erp.my-company.com install-app it_management`

(where erp.my-company.com is your custom site name)

After the code has run re-set permissions within the frappe-bench folder with

`chown -R frappe:frappe *`

Then run a

`bench migrate`

`bench restart`

Once finished you should see IT Managment on you dashboard.

If you have any question, please create an issue.
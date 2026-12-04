# Naap (demo)

A clickable prototype of an app that connects customers with local workers: blouse and maggam work, dress stitching, carpentry, home food, mehendi and beauty, handmade crafts, tuition, and child and pet care. "Naap" is a placeholder name.

## Screenshots
These screenshots show the demo's customer, maker and admin views. All people and details are fictional.

<table>
	<tr>
		<td><img src="Screenshots/demo%20-%201.png" width="420" alt="Naap mobile verification screen"></td>
		<td><img src="Screenshots/demo%20-%202.png" width="420" alt="Customer home with available service groups"></td>
	</tr>
	<tr>
		<td><img src="Screenshots/demo%20-%203.png" width="420" alt="Maker view with a customer request and quote form"></td>
		<td><img src="Screenshots/demo%20-%204.png" width="420" alt="Admin overview with order counts and maker list"></td>
	</tr>
	<tr>
		<td><img src="Screenshots/demo%20-%205.png" width="420" alt="Admin maker list continued"></td>
		<td><img src="Screenshots/demo%20-%206.png" width="420" alt="End of the admin view and demo information"></td>
	</tr>
</table>

## Run it
Open `index.html` in a browser. There is nothing to install or build. Fonts load from Google Fonts.

## Try it
1. Verify with the sample mobile number and the code shown on screen.
2. As Customer, pick a group and service, then post a request.
3. As Maker, choose a worker in that group and send a quote.
4. As Customer, accept it. As Maker, move the order to Delivered. Rate it as Customer.

## What is simulated
- OTP: generated in the browser, no SMS is sent
- Aadhaar check: a pass or fail dropdown, no Aadhaar number is collected
- People, prices and addresses are made up
- No server, database or payments; data is lost on reload

Do not enter real personal details. The code has no real security and is not ready for production.

## Needed for a real app
Server and database, real OTP service, an approved identity verification method, role-based login (anyone can currently open Admin), payments, privacy policy and consent records.

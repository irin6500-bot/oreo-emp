<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Discord Staff Application Form</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .container { max-width: 650px; margin: auto; }
    label { font-weight: bold; display: block; margin-top: 12px; }
    input, textarea { width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box; }
    button { margin-top: 16px; padding: 10px 15px; cursor: pointer; }
  </style>
</head>
<body>
  <div class="container">
    <h2>Discord Staff Application Form</h2>

    <!-- Replace YOUR_EMAIL_HERE with your email -->
    <form action="https://formsubmit.co/shahriar.2007y@gmail.com" method="POST">
      <input type="hidden" name="_captcha" value="false">

      <label>Real Name:</label>
      <input type="text" name="Real Name" required>

      <label>Age:</label>
      <input type="number" name="Age" required>

      <label>Date of Birth:</label>
      <input type="date" name="Date of Birth" required>

      <label>Discord User (Required):</label>
      <input type="text" name="Discord User" required>

      <label>Discord User ID (Required):</label>
      <input type="text" name="Discord User ID" required>

      <label>How long have you been in our server?</label>
      <input type="text" name="Time in Server" required>

      <label>How active are you daily?</label>
      <input type="text" name="Daily Activity" required>

      <label>Have you been staff in any other server? If yes, explain:</label>
      <textarea name="Previous Staff Experience" rows="3"></textarea>

      <label>What skills or experience do you have as staff?</label>
      <textarea name="Staff Skills" rows="3"></textarea>

      <label>Anything else we should know about you?</label>
      <textarea name="Other Information" rows="3"></textarea>

      <!-- New question added -->
      <label>Give us your email:</label>
      <input type="email" name="Applicant Email" required>

      <button type="submit">Submit Application</button>
    </form>
  </div>
</body>
</html>

# Intro:

This vulnerability happens when a web app takes the user and redirects them to the given value without doing any validation. An attacker can abuse this vulnerability to redirect users to a malicious web page. This attack requires a form of social engineering.

# Impact:

<img width="875" alt="Screenshot 2023-06-17 at 20 53 56" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/1bf001cf-ffec-44a1-bbc9-a450d8991b66">

# Example:

<img width="875" alt="Screenshot 2023-06-17 at 20 54 20" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/32169547-618b-47eb-a8c3-1e439e9ee5cd">

<img width="875" alt="Screenshot 2023-06-17 at 20 54 38" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/c06a74e2-2d6a-4ef2-a4fe-98d908d04978">

<img width="875" alt="Screenshot 2023-06-17 at 20 54 50" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/3ca9794d-8755-4116-b1df-b26f3c9b7dd3">

<img width="875" alt="Screenshot 2023-06-17 at 20 55 19" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/134a433e-5b77-4efe-b451-ecba37d8008f">

<img width="875" alt="Screenshot 2023-06-17 at 20 55 54" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/003be40c-4448-4009-ae30-207ec6d9187e">

<img width="875" alt="Screenshot 2023-06-17 at 20 56 48" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/e8b3e955-fbad-4e06-b911-6a9f274c6f50">

# Example:

<img width="875" alt="Screenshot 2023-06-17 at 20 57 09" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/2754f702-983d-4226-88ce-41156690d85c">

<img width="875" alt="Screenshot 2023-06-17 at 20 57 44" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/025b5908-0a7f-4c20-bbb5-f31956d0e99a">

<img width="875" alt="Screenshot 2023-06-17 at 20 58 02" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/e8b8d0fa-e2f8-467e-81ec-a7234a879fe1">

# Real World:

<img width="875" alt="Screenshot 2023-06-17 at 20 58 53" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/71b686b9-d644-475f-a34c-1b9359403e92">

# Defence:

- Inputs should be mapped to a set of fixed input values, rather than the actual url.
- The web app has to translate these values into the target url.
- Ex: **1** = `zexample.com` and **2** = `bing.com`
- Show a warning that the user is about to leave the site
- Try and avoid redirects and forwards
- Ensure that the supplied value is valid

<img width="875" alt="Screenshot 2023-06-17 at 21 01 29" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/8dfff1f9-a61d-4f22-bd2a-0e768f4b1814">

<img width="875" alt="Screenshot 2023-06-17 at 21 01 50" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/b61fc120-694f-42e5-a10c-f0e1bf8a235d">

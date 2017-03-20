Get Request
------------------------------------------------------------------------------------------------------------------
Download the JSON Object package from the Asset Store. 
Include UnityEngine.Networking in your script. 
Add this IEnumerator in your script:

	IEnumerator postScore() {
		WWWForm form = new WWWForm ();
		form.AddField("score", username);
		WWW postRequest = new WWW("http://localhost:3000/scores", form);
		yield return postRequest;
	}

4. Start a coroutine when you want to run the IEnumerator:
        
        public void Submit(){
                username = input.text;
                StartCoroutine (postScore ());
        }
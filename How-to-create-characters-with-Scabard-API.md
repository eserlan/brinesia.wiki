Sure, here's a step-by-step guide on how to create and update a character in Scabard:

### Creating a New Character:

1. **Login to your Scabard account.**
   Visit Scabard's website and login with your credentials.

2. **Navigate to the campaign.**
   From your dashboard, click on the campaign you want to create a character in.

3. **Create a new character.**
   Click on "New Character" from the sidebar menu. This will open a new form for creating a character.

4. **Fill in the details.**
   Fill in the necessary fields such as character name, description, and others according to your character concept.

5. **Save the character.**
   Once you have filled in the character details, click on "Save". Your character will now be created and added to your campaign.

### Updating an Existing Character:

1. **Login to your Scabard account.**
   Visit Scabard's website and login with your credentials.

2. **Navigate to the campaign and character.**
   From your dashboard, click on the campaign that your character is in. Then find the character you want to update in the list of characters.

3. **Open the character for editing.**
   Click on the character's name to open their details, then click on "Edit" to open the form for updating the character.

4. **Update the details.**
   Change the fields you want to update such as the character's name, description, and others according to your character concept.

5. **Save the updates.**
   Once you have made your changes, click on "Save". Your character will now be updated.

### Updating a Character through Scabard's REST API:

1. **Prepare the data for updating the character.**
   Based on the Scabard's API Documentation, prepare the necessary data such as username, access key, character ID, and the updated details of the character.

2. **Send a POST request to Scabard's API.**
   Execute a curl command in your terminal, similar to the example below:
   
   ```bash
   curl -X POST https://www.scabard.com/api/v0/campaign/[campaign_id]/character/[character_id] -H "username: [your_username]" -H "accessKey: [your_access_key]" -d 'name=[new_name]' -d 'briefSummary=[new_summary]' -d 'description=[new_description]' -d 'secrets=[new_secrets]' -d 'concept=Character'
   ```
   
   Replace the placeholders `[campaign_id]`, `[character_id]`, `[your_username]`, `[your_access_key]`, `[new_name]`, `[new_summary]`, `[new_description]`, and `[new_secrets]` with the actual values.

3. **Check the response.**
   Scabard's API will respond with a status indicating whether the operation was successful or not. If successful, your character will now be updated. If not, check the error message for troubleshooting.

Remember, using Scabard's REST API requires technical knowledge about APIs and command line interfaces. The traditional website interface is recommended for most users.
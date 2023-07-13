# I asked

>Pls extrapolate on what the next actions the Younglings could take

Based on the session logs, the group known as the Younglings are currently exploring a Dwarven vault filled with traps, guardians, and likely, secrets. Here are some potential next actions they could take:

1. **Further Exploration:** The vault is likely vast and filled with many hidden rooms and secrets. The Younglings could continue their exploration, being cautious of potential traps and guardians that still might be lurking around. They could look for maps, clues, or other indications of areas they haven't yet explored.

2. **Study the Orb:** The Younglings have found an Orb and experienced a vision. They could spend time studying the Orb, trying to understand its properties, origins, and purpose. This could involve magical analysis, historical research, or even seeking advice from knowledgeable allies or sources.

3. **Research Dwarven History:** Given that they are in a Dwarven vault, understanding more about Dwarven culture, history, and engineering could help them navigate the vault more effectively. This might involve reading any inscriptions or carvings they come across, or recalling relevant historical or cultural facts.

4. **Prepare for Potential Conflicts:** The presence of guardians suggests that the vault is still being protected, and there could be more formidable opponents ahead. The Younglings might want to ensure they are in top fighting condition, checking their equipment, healing any wounds, and maybe even setting up defensive measures or plans.

5. **Find an Exit:** Depending on the situation, finding an exit or escape route could be a priority, especially if they have already retrieved valuable items like the Orb. Ensuring a safe way out would be crucial, especially if they have stirred up the vault's defenses.

6. **Reach out to Allies or Mentors:** The Younglings could reach out to their mentors or allies for advice, especially if they are unsure of their next steps or if they face an obstacle they can't overcome on their own. They may have tools or knowledge that could be helpful.

7. **Plan for what to do with the Orb:** If the Orb turns out to be powerful or valuable, the Younglings will need to decide what to do with it. This could involve selling it, using it, hiding it, or potentially returning it to its rightful owners.

Please note that these are suggestions based on the information available, and the best course of action would depend on the specific details of the campaign and the characters' abilities, resources, and goals.


# Chad's code

```

# Find all connections related to the CCategory 'Session Log'
session_log_connections = [conn for conn in campaign_data['conns'] if conn['fromid'] == ccategory_page['id'] or conn['toid'] == ccategory_page['id']]

# Extract the connected entity IDs
connected_entity_ids = {conn['fromid'] for conn in session_log_connections if conn['fromid'] != ccategory_page['id']}
connected_entity_ids.update(conn['toid'] for conn in session_log_connections if conn['toid'] != ccategory_page['id'])

# Find the connected entities in the 'pages' data
session_logs = [page for page in campaign_data['pages'] if page['id'] in connected_entity_ids]

# Create a dataframe to display the session logs in table form
session_logs_df = pd.DataFrame([{"ID": log['id'], "Concept": log['concept'], "Name": log['page']['name']} for log in session_logs])
session_logs_df

# Add brief summary to the dataframe
session_logs_df = pd.DataFrame([{"ID": log['id'], 
                                 "Name": log['page']['name'], 
                                 "Brief Summary": log['page']['briefSummary'], 
                                 "Description": log['page']['description']} for log in session_logs])
session_logs_df
```
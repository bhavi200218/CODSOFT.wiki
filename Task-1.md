Welcome to the CODSOFT wiki!


import re

def chatbot_response(user_input):
    user_input = user_input.lower()

    if re.search(r'\b(hi|hello|hey)\b', user_input):
        return "Hello! How can I assist you today?"

    elif re.search(r'\b(how are you|how are you doing)\b', user_input):
        return "I'm just a chatbot, but I'm here to help. What can I do for you?"

    elif re.search(r'\b(goodbye|bye|see you later)\b', user_input):
        return "Goodbye! Have a great day!"

    else:
        return "I'm sorry, I didn't understand that. Can you please rephrase your question?"

# Main loop for chatting
print("Chatbot: Hello! Type 'exit' to end the conversation.")
while True:
    user_input = input("You: ")
    if user_input.lower() == 'exit':
        print("Chatbot: Goodbye!")
        break
    response = chatbot_response(user_input)
    print("Chatbot:", response)
* 
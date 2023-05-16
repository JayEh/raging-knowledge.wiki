<h1>RAGing Knowledge: Getting Started Guide</h1>

Welcome to the future, knowledge explorer! We're thrilled you've chosen RAGing Knowledge, your new personal assistant that delves into your documents to uncover valuable insights. Let's kickstart your journey into this exciting world of data exploration.

<h2>Step 1: OpenAI API Key</h2>

To begin, you'll need an OpenAI API key. While our application is free to use, employing the power of OpenAI's GPT-based model does come with its own costs, payable directly to OpenAI. You can acquire your API key [from OpenAI](https://platform.openai.com/overview).

Once you have your key, simply copy and paste it into **api_key.txt** file in the application's root folder. This key is your gateway to the advanced capabilities of RAGing Knowledge.

> You must enter your API key. The application will create an _empty_ **api_key.txt** file the first time it runs, put the API key in here. Restart the application to enable the API key. Your API key is private and should not be shared with anyone.

Before proceeding, please carefully review OpenAI's [Terms of Use](https://openai.com/policies/usage-policies). Given that you will be sending your data to OpenAI, consider any privacy implications this may entail. We want you to feel comfortable and informed while using RAGing Knowledge. Your data's security is important to us.

<h2>Step 2: Your Documents</h2>

Next, gather your documents. RAGing Knowledge currently supports .txt files. So, if you can copy and paste it into a .txt file, our app can handle it! Do note, however, that our current version does not support images.

Place your .txt files into the 'Documents' folder. This is where RAGing Knowledge will look to provide you with comprehensive and insightful answers.


<h2>Step 3: Create Embeddings</h2>

Once you've populated the 'Documents' folder, launch the app and navigate to the 'Settings' screen. This is where you'll generate embeddings for your documents. If a document's row is red, it's waiting for you to create its embeddings. Once the embeddings are created, the row will turn green, indicating your document is ready to be queried.

> Embeddings are essential and the application cannot function without them. When no embeddings are present the chat feature is disabled. You can create embeddings from the Settings window.

Curious about how embeddings work? [Learn more!](https://github.com/JayEh/raging-knowledge/wiki/Understanding-Embeddings-and-Vector-Search-in-RAGing-Knowledge)

<h2>Step 4: Your First Query</h2>

It's time for the exciting part! On the home screen, you'll find a text area for typing your questions. Craft your first query and hit the 'Send' button. RAGing Knowledge will delve into your documents, retrieve relevant information, and present you with a comprehensive answer.

You can view your previous questions and answers in the 'Chat History' section on the left. The 'Status' area in the lower left corner will keep you informed about what your application is currently doing.

[Learn more about how RAGing Knowledge answers your questions!](https://github.com/JayEh/raging-knowledge/wiki/Answer-Area)

<hr>

And voila! You're now ready to start exploring with RAGing Knowledge. Embrace the power of your data and discover answers you didn't know were there. Start your journey with RAGing Knowledge today!

Happy exploring!
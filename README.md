![Financial Trail Logo](https://github.com/sergio-lacerda/Financial-Trail/blob/master/Preview/logo.webp "Financial Trail Logo")

# Financial Trail - Indicators For Success

## 📊 Transforming Financial Data into Insights

Financial Trail is a financial data application designed to consume stock market data through a REST API and transform raw information into meaningful financial indicators, historical analyses, charts, and visual insights.

Users can search for stock tickers and explore information such as price movements, dividend history, annual dividend payments, and valuation indicators.

## 📖 The Story Behind the Project

The story of Financial Trail began with a personal learning project developed in JavaScript. Its goal was simple: explore how to consume a stock market REST API and present financial data in a more accessible way.

The project eventually caught the attention of **Financial Modeling Prep (FMP)**, whose team contacted me with an invitation to develop a solution using their financial data API.

This opportunity led to the development of Financial Trail, a .NET application that consumes financial market data provided by FMP, processes and organizes it using LINQ and C#, and transforms it into indicators, charts, and analytical insights.

What started as a personal learning exercise evolved into an opportunity to apply my development skills to a practical challenge proposed by an international company.

## 🌎 About the Project

Financial Trail allows users to explore stock market information by entering a stock ticker. It retrieves financial data from the Financial Modeling Prep (FMP) API, processes the information, and presents it through interactive charts, tables, and financial indicators.

The application brings together different perspectives of a stock's performance, including intraday price movements, historical prices, dividend payments, and valuation metrics, making financial information easier to explore and understand.

## 🚀 Features

- 📊 Interactive financial charts powered by Google Charts
- 📈 Stock market indicators and historical analyses
- 🔄 Stock market data retrieval through the Financial Modeling Prep (FMP) API
- 🧮 Data processing using LINQ and Lambda Expressions
- 🌐 ASP.NET Core MVC architecture
- 📱 Responsive interface built with Bootstrap

## 📊 Available Indicators

Enter a stock ticker to retrieve and explore the following financial information:

- 📈 Intraday Price Movements
  - Candlestick chart showing intraday price variations.
- 💰 Dividend History
  - Table displaying the latest 8 dividend payments, including dates and amounts.
- 📅 Annual Dividends
  - Column chart showing total dividends paid per year over the last 10 years.
- 📉 Historical Stock Prices
  - Line chart showing daily stock price variations over a selected period (typically 1 year).
- 📊 P/E Ratio vs. Stock Price (5 Years)
  - Combined chart showing yearly P/E ratios and average stock prices.

## 🖼️ Screenshots
<br />

![Financial Trail Main Page](https://github.com/sergio-lacerda/Financial-Trail/blob/master/Preview/index.png "Financial Trail Main Page")

![Financial Trail Intraday Indicators](https://github.com/sergio-lacerda/Financial-Trail/blob/master/Preview/intraday.png "Financial Trail Intraday Indicators")

![Financial Trail Dividends](https://github.com/sergio-lacerda/Financial-Trail/blob/master/Preview/dividends.png "Financial Trail Dividends")

![Financial Trail Stock Historical Price](https://github.com/sergio-lacerda/Financial-Trail/blob/master/Preview/historical.png "Financial Trail Stock Historical Price")

![Financial Trail P/E Ratio](https://github.com/sergio-lacerda/Financial-Trail/blob/master/Preview/peratio.png "Financial Trail P/E Ratio")

<br />

## 🧱 Architecture

This project follows a standard ASP.NET Core MVC architecture, focusing on clarity and separation of concerns rather than complexity.

- Controllers handle user inputs (stock ticker) and requests
- Model manages communication with the external API (FMP)
- Data processing is performed using LINQ and Lambda Expressions
- Views render charts and tables using Google Charts

## 🛠️ Technologies 

### Backend

![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-5C2D91?style=for-the-badge&logo=.net&logoColor=white)

- **.NET Core 7** using **MVC** architecture.
- **REST API** development.
- Queries with **LINQ & Lambda Expressions**.

### Frontend
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

- **UI/UX:** Responsive design with **Bootstrap** and **Bootstrap Icons**.
- **Interactivity:** DOM manipulation using **JavaScript** and **jQuery**.
- **Dashboards:** Financial data visualization with **Google Charts**.

## ⚙️ Installation

Please, follow the steps below to run the project locally:
    
### 1. Clone the repository

```console
git clone https://github.com/sergio-lacerda/Financial-Trail.git
```
   
### 2. Settings for the project

- Edit the **appsettings.json** file and set your Financial Modeling Prep (FMP) API key.

```json
"FMP_API_Key": "Your API Key goes here" 
```
   
### 3. 🔑 How to Obtain an API Key

All financial data used in this project is provided by the Financial Modeling Prep (FMP) API.

To use the application, you need your own API key:

- Sign up on the FMP website and choose a plan  [Get your API Key](https://intelligence.financialmodelingprep.com/pricing-plans)
- Receive your personal API key
- Add it to the project configuration as described above

### 4. Run the project
Open the solution file (.sln) in Visual Studio and press F5 or click "Run".

## 🎯 Use Cases

This project is useful for:

- Learning how to consume REST APIs in .NET
- Practicing data transformation with LINQ
- Building financial dashboards
- Understanding how to turn raw data into visual insights
- Demonstrating full-stack development skills in a portfolio

## ⚠️ Disclaimer

This is a non-commercial sample application intended for educational purposes only.

- Not intended for production use
- No guarantee of data accuracy
- Not designed for integration with other systems

All financial data is owned and provided by Financial Modeling Prep (FMP).


## 🤝 Contributing

Feel free to:

- Fork this repository
- Open issues
- Submit pull requests
- ⭐ Support

If you find this project useful, consider giving it a star on GitHub!

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

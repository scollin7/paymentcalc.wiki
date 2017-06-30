shinyUI(fluidPage(
  titlePanel("Payment Calculator"),
  
  sidebarLayout(
    sidebarPanel(
      helpText("See how autopayment can reduce the amount of time to pay off your credit account!"),
      numericInput("balance", label = h3("Current Balance"), value = 1000),
      numericInput("interest_rate", label = h3("Interest Rate"), value = 14),
      numericInput("currentpayment", label = h3("Current Payment"), value = 50),
      sliderInput("selectedpayment", 
                  label = "Selected Payment Amount:",
                  min = 0, max = 100, value = 50)
      ),
    mainPanel(
      textOutput("text2"),
      textOutput("text1"),
      plotOutput("graph")
    )
  )
))
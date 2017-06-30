shinyUI(fluidPage(
  titlePanel("Payment Calculator"),
  
  sidebarLayout(
    sidebarPanel(
      helpText("See how autopayment can reduce the amount of time to pay off your credit account!"),
      
      selectInput("var", 
                  label = "Choose a variable to display",
                  choices = c("Percent White", "Percent Black",
                              "Percent Hispanic", "Percent Asian"),
                  selected = "Percent White"),
      
      sliderInput("range", 
                  label = "Range of interest:",
                  min = 0, max = 100, value = c(0, 100))
      ),
    
    mainPanel(
      textOutput("text1"),
      textOutput("text2")
    )
  )
))
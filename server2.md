source("payment.R")
shinyServer(
  function(input, output) {
   
    output$text2 <- renderText({
      datainput = reactive({payment(input$balance,input$interest_rate,input$currentpayment)})
      months = payment(input$balance,input$interest_rate,input$currentpayment)
      paste("It will take you ",
            months[1],
            "months to complete your account.
            Your last payment will be in",
            months[2], months[3])
    })
    output$text1 <- renderText({
      autodatainput = reactive({autopayment(input$balance,input$interest_rate,input$currentpayment)})
      automonths = autopayment(input$balance,input$interest_rate,input$selectedpayment)
      paste("It will take you ",
            automonths[1],
            "months to complete your account with the selected autopayment.")
    })
    output$graph <- renderPlot({
      months = payment(input$balance,input$interest_rate,input$currentpayment)
      automonths = payment(input$balance,input$interest_rate,input$currentpayment)
      qplot(x=c("Current", "Autopay"), y=c(months[1], automonths[1]),
            xlab = "Payment Amount", ylab = "Length to Pay Off")})
    val <- reactive({input$currentpayment})
    # Control the value, min, max, and step.
    # Step size is 2 when input value is even; 1 when value is odd.
    reactive({updateSliderInput(session, "selected payment", value = val,
                      min = val, max = val+100, step = 1)})
  }
)
payment = function(balance, interest_rate, payment) {
  count = 0
  enddate = Sys.Date()
  while(balance>0)
    {count = count+1
    enddate = enddate %m+% months(1)
  interest_paid = ((interest_rate/100)/12)*balance
  principal_paid = payment - interest_paid
  balance = balance - principal_paid}
  values = c(count, month(enddate), year(enddate))
}

autopayment = function(balance, interest_rate, autopayment) {
  count = 0
  enddate = Sys.Date()
  while(balance>0)
  {count = count+1
  enddate = enddate %m+% months(1)
  interest_paid = ((interest_rate/100)/12)*balance
  principal_paid = autopayment - interest_paid
  balance = balance - principal_paid}
  autovalues = c(count, month(enddate), year(enddate))
}


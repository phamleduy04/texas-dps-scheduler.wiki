Since TX DPS implements [auth endpoint changes](https://github.com/phamleduy04/texas-dps-scheduler/issues/175) the app is not working anymore.

I have implement a few options here.

## Manually
> [!IMPORTANT]  
> This strategy currently not working with Docker.


- Edit `config.yml` file:

```yaml
  captcha:
    # Avaliable options: solver, browser or manual
    strategy: 'manual'
    # solverOptions:
    #   # Avaliable options: capsolver
    #   solverService: ''
    #   solverApiToken: ''
```

How to get auth token: [here](https://github.com/phamleduy04/texas-dps-scheduler/wiki/How-to-get-Auth-Token)


## Browser Solving

> [!IMPORTANT]  
> This strategy currently not working with Github Codespaces. If you want to use this app on Codespaces consider using solver options.

This one will actually spins up a broswer, enter the user infomation to get the auth token. 

Set `captcha` section like this:

```yaml
  captcha:
    # Avaliable options: solver, browser or manual
    strategy: 'browser'
    # solverOptions:
    #   # Avaliable options: capsolver
    #   solverService: ''
    #   solverApiToken: ''
```

## External Solver (require payment)

> [!IMPORTANT]  
> I tried with 2captcha but it didn't work. So it will really depends on the quality of the solving service.

This one will use an external captcha solving service (like capsolver) to solve it. Price is cheap (around $0.0030 per solve). 1 solve last around 20 minutes, so if a booking take 5 hours will cost you around 15 solves (around $0.045).

If you don't have a Capsolver's account, [create here](https://dashboard.capsolver.com/passport/register?inviteCode=EH-lHbISDqj5) (referral link).

Setup in your `config.yml` file:

```yaml
  captcha:
    # Avaliable options: solver, browser or manual
    strategy: 'solver'
    solverOptions:
      # Avaliable options: capsolver, 2captcha
      solverService: 'capsolver'
      solverApiToken: '<YOUR_TOKEN>'
```




